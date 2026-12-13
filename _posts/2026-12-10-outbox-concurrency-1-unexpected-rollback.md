---
title: "아웃박스 동시 처리에서 출고 중복 막기 (1) — 예외를 잡았는데 왜 롤백될까"
description: "여러 릴레이가 같은 아웃박스 이벤트를 동시에 처리할 때 발생한 UnexpectedRollbackException의 원인을 재현 테스트와 로그로 추적한 과정을 정리합니다."
date: 2026-12-10 12:01:00 +0900
categories: ["[개인 프로젝트] OMS + WMS", "99. 개인 복기 노트"]
tags: [outbox, spring, transaction, concurrency, jpa]
mermaid: true
---

> 이 시리즈는 작성자가 개인적으로 복기하기 위한 기록입니다. 본문은 대부분 LLM이 작성했습니다.
{: .prompt-info }

## 시리즈 목차

**아웃박스 동시 처리에서 출고 중복 막기**

- [0편: 이 고민이 생긴 흐름]({% post_url 2026-12-10-outbox-concurrency-0-background %})
- **1편: 예외를 잡았는데 왜 롤백될까 (현재 글)**
- [2편: 경합을 막는 방법 비교]({% post_url 2026-12-10-outbox-concurrency-2-prevent-duplicate %})

## 이 글의 방향

분명히 `try/catch`로 예외를 잡았는데, 왜 메서드가 끝난 뒤에 트랜잭션이 롤백될까?

개인 프로젝트에서 결제 후 출고 생성을 아웃박스로 분리하고, 여러 릴레이가 같은 이벤트를 동시에 처리하는 상황을 테스트하다 이 질문을 만났다. [OMS·WMS 프로젝트 소개]({% post_url 2026-11-10-oms-wms-lab-introduction %})

- **문제** — 같은 이벤트를 동시에 처리하는 테스트가 `UnexpectedRollbackException`으로 실패했다. 출고 생성 실패는 `catch`에서 처리하도록 되어 있었다.
- **고민** — 예외를 잡았는데 왜 커밋 단계에서 실패할까? 출고는 몇 개가 만들어졌고, 이벤트 상태는 어떻게 남았을까?
- **원인** — 동시에 들어온 요청들이 모두 "출고 없음"을 확인하고 insert했고, 유니크 제약 위반 예외가 리포지토리의 트랜잭션 경계를 지나면서 바깥 트랜잭션 전체가 rollback-only로 표시됐다.

테스트를 쓰기 전에 정책을 채우고, 이 예외를 버그로 판단하기까지의 흐름은 0편에 정리했다. 이 글에서는 재현 테스트를 만들고, 로그와 스택 트레이스로 원인을 좁혀 간 과정을 정리한다. 해결 방법의 비교와 적용은 2편에서 다룬다.

## 1. 상황: 여러 릴레이가 같은 이벤트를 처리할 수 있다

결제가 완료되면 결제 트랜잭션 안에서 "이 주문의 출고를 생성해 달라"는 이벤트를 아웃박스 테이블에 기록한다. 스케줄러(릴레이)는 주기적으로 대기 중인 이벤트를 조회하고, 이벤트 한 건마다 트랜잭션을 열어 출고를 생성한다. 이 구조를 정한 과정은 [스케줄러의 트랜잭션 경계 글]({% post_url 2026-12-07-outbox-scheduler-transaction-boundary %})에 정리했다.

애플리케이션 인스턴스가 여러 대라면 릴레이도 여러 개가 동시에 돈다. 그래서 동시 실행에 대해 아래 정책을 정했다.

- 여러 릴레이가 같은 이벤트의 처리를 시도하는 것은 허용한다.
- 출고는 하나만 생성되어야 한다.
- 한 이벤트의 처리에서 예외가 발생해도 같은 실행의 나머지 이벤트는 계속 처리한다.
- 경합으로 인한 실패는 예상된 상황으로 보고 낮은 로그 수준으로 남긴다.

처리 코드는 단순화하면 아래와 같았다. 이미 출고가 있으면 중복으로 종료하고, 출고 생성에 실패하면 실패를 기록한다.

```java
@Component
public class ShipmentScheduler {

    @Scheduled(fixedRate = 10_000)
    public void run() {
        List<OutboxEvent> events = outboxEventRepository.findPending();
        for (OutboxEvent event : events) {
            shipmentService.createShipmentFromEvent(event.getId()); // 이벤트 한 건 = 트랜잭션 하나
        }
    }
}

@Service
public class ShipmentService {

    @Transactional
    public void createShipmentFromEvent(Long eventId) {
        OutboxEvent event = outboxEventRepository.findById(eventId).orElseThrow();
        Long orderId = event.orderId();

        if (shipmentRepository.findByOrderId(orderId).isPresent()) { // ① 이미 출고가 있으면
            event.markAlreadyProcessed();                             //    중복으로 종료
            return;
        }

        try {
            createShipment(orderId);                                  // ② 출고 생성
        } catch (Exception e) {
            event.markFailed();                                       // ③ 실패 기록 후 정상 종료
            log.error("출고 생성 실패: eventId={}", eventId, e);
            return;
        }

        event.markProcessed();
    }

    @Transactional
    public void createShipment(Long orderId) {
        shipmentRepository.save(new Shipment(orderId));
    }
}
```

`shipment` 테이블의 `order_id`에는 유니크 제약이 걸려 있다.

## 2. 재현: 같은 이벤트를 동시에 처리하는 테스트

### 동시에 출발시키기

스레드 풀에 작업을 넣기만 하면, 먼저 준비된 스레드가 먼저 실행되어 사실상 순차 실행이 될 수 있다. 그래서 `CountDownLatch`로 출발선을 맞췄다. 작업 안에서 난 예외가 묻히지 않도록 `Future`를 모아 `get()`으로 확인했다.

```java
class ShipmentSchedulerConcurrencyTest extends IntegrationTest {

    @Test // @Transactional을 붙이지 않는다
    void 동시에_같은_이벤트를_처리해도_출고는_하나만_생성된다() throws Exception {
        // given: PENDING 상태의 출고 생성 이벤트 하나
        OutboxEvent event = outboxEventRepository.save(pendingShipmentEvent(orderId));

        int threadCount = 10;
        ExecutorService executor = Executors.newFixedThreadPool(threadCount);
        CountDownLatch ready = new CountDownLatch(threadCount);
        CountDownLatch start = new CountDownLatch(1);
        List<Future<?>> futures = new ArrayList<>();

        try {
            for (int i = 0; i < threadCount; i++) {
                futures.add(executor.submit(() -> {
                    ready.countDown();
                    start.await();      // 모든 스레드가 준비될 때까지 대기
                    scheduler.run();
                    return null;        // Callable로 만들어 예외를 Future로 전달
                }));
            }
            ready.await();
            start.countDown();          // 동시에 출발

            for (Future<?> future : futures) {
                future.get();           // 작업 안의 예외가 ExecutionException으로 전달된다
            }
        } finally {
            executor.shutdownNow();
        }

        // then: 이벤트는 처리 완료, 출고는 하나
        assertThat(outboxEventRepository.findById(event.getId()).get().getStatus())
                .isEqualTo(OutboxEventStatus.PROCESSED);
        assertThat(countShipmentOf(orderId)).isEqualTo(1L);
    }
}
```

테스트를 작성하면서 정리한 내용은 세 가지다.

- **테스트 메서드에 `@Transactional`을 붙이지 않는다.** 테스트 트랜잭션은 테스트 스레드에만 묶여 있고 끝나면 롤백된다. 작업 스레드는 각자 새 트랜잭션을 열기 때문에, 커밋되지 않은 given 데이터를 보지 못한다. 데이터 정리는 테스트마다 테이블을 비우는 `@BeforeEach`에 맡겼다.
- **람다에 `return null`을 둔다.** 반환값이 없는 람다는 `Runnable`로 해석되어 `start.await()`의 `InterruptedException`을 던질 수 없다. 값을 반환하면 `Callable`이 되어 예외를 그대로 던지고, `Future.get()`에서 받을 수 있다.
- **출고 개수는 `count`로 센다.** `Optional`을 반환하는 `findByOrderId`는 행이 2개 이상이면 단언문이 아니라 조회 예외로 실패한다. 실패 이유가 바로 보이도록 개수를 직접 세어 비교했다.

### 결과

스레드 10개로 3번 실행했고 3번 모두 같은 예외로 실패했다. 단언문까지 가지 못하고 `future.get()`에서 실패했다.

```
java.util.concurrent.ExecutionException:
  org.springframework.transaction.UnexpectedRollbackException:
    Transaction silently rolled back because it has been marked as rollback-only
  at ShipmentService.createShipmentFromEvent(<generated>)
  at ShipmentScheduler.run(...)
```

## 3. 가설과 검증

### 오해 하나: 중복 확인은 영속성 컨텍스트만 보는 걸까?

처음에는 ①의 `findByOrderId`가 JPA 영속성 컨텍스트에서만 조회해서, 다른 트랜잭션이 만든 출고를 보지 못하는 줄 알았다.

확인해 보니 그렇지 않았다. 1차 캐시를 먼저 확인하는 것은 **기본 키 조회**(`findById`)뿐이고, `findByOrderId` 같은 쿼리 메서드는 JPQL로 실행되어 항상 DB에 SQL을 보낸다. 순차적으로 재처리되는 상황에서는 이 확인이 중복 출고를 막고 있었다.

### 단서 하나: 유니크 제약 위반

실패한 실행의 로그를 보니 10개 스레드 중 9개에서 같은 경고가 찍혀 있었다.

```
WARN  [pool-2-thread-4] o.h.orm.jdbc.error : Duplicate entry '1' for key 'shipment.uk_shipment_order_id'
WARN  [pool-2-thread-5] o.h.orm.jdbc.error : Duplicate entry '1' for key 'shipment.uk_shipment_order_id'
...
```

여러 스레드가 ①의 확인을 통과해 ②의 insert까지 갔고, 먼저 커밋한 한 건을 뺀 나머지는 유니크 제약에 걸렸다는 뜻이다. 출고가 여러 개 생기는 것은 DB 제약이 막고 있었다.

### 단서 둘: catch는 동작했다

그렇다면 `catch`에서 유니크 제약 위반을 잡도록 하면 되지 않을까? 로그를 더 보니 이미 잡히고 있었다.

```
ERROR [pool-2-thread-2] c.s.omswms.shipment.ShipmentService : 출고 생성 실패: eventId=1
org.springframework.dao.DataIntegrityViolationException: could not execute statement
  [Duplicate entry '1' for key 'shipment.uk_shipment_order_id'] ...
```

③의 로그가 찍혔으므로 `catch`는 예외를 잡았고, 메서드는 정상적으로 `return`했다. 그런데 스케줄러에 전달된 것은 `UnexpectedRollbackException`이었다. 이 예외는 메서드 본문이 아니라 **메서드가 끝난 뒤 트랜잭션을 커밋하는 단계**에서 나온다.

남은 질문은 "예외를 잡았는데, 누가 트랜잭션을 롤백하도록 표시했는가"였다.

## 4. 원인

### 확인과 실행 사이의 경합

10개 트랜잭션이 거의 동시에 ①을 실행한다. 이 시점에는 아무도 출고를 커밋하지 않았으므로 모두 "출고 없음"을 받는다. MySQL InnoDB의 기본 격리 수준인 `REPEATABLE READ`에서 일반 `SELECT`는 다른 트랜잭션이 커밋하지 않은 행을 읽지 않는다.

확인(check)과 실행(act)이 원자적이지 않아서, 그 사이에 다른 트랜잭션이 끼어들 수 있었던 것이다.

### 예외가 지나간 트랜잭션 경계

예외가 생긴 곳에서 `catch`까지 오는 길에는 트랜잭션 경계가 하나 있었다.

1. **`createShipment()`의 `@Transactional`은 적용되지 않는다.** 같은 클래스 안에서 `this.createShipment()`로 직접 호출하므로 프록시를 거치지 않는다. [이전 글]({% post_url 2026-12-07-outbox-scheduler-transaction-boundary %})의 "주의할 점"에서 다룬 자기 호출 문제다.
2. **`shipmentRepository.save()`는 프록시를 거친다.** Spring Data JPA의 기본 구현인 `SimpleJpaRepository`의 `save()`에는 `@Transactional`이 붙어 있다. 바깥에 이미 트랜잭션이 있으므로 기본 전파 방식 `REQUIRED`에 따라 새 트랜잭션을 만들지 않고 **참여**한다.
3. **insert는 `save()` 안에서 바로 실행된다.** 출고 ID는 `IDENTITY` 방식이라, 엔티티를 저장하는 시점에 INSERT가 나간다. 그래서 유니크 제약 위반도 `save()` 안에서 발생한다.
4. **참여한 트랜잭션의 경계를 런타임 예외가 빠져나가면, Spring은 공유 트랜잭션 전체를 rollback-only로 표시한다.** 참여한 쪽은 트랜잭션을 혼자 롤백할 수 없기 때문이다. 이 표시는 이후에 예외를 잡아도 지워지지 않는다.
5. 예외는 `DataIntegrityViolationException`으로 변환되어 ③에서 잡힌다. 이벤트에 실패를 기록하고 메서드는 정상 종료한다.
6. 바깥 트랜잭션의 프록시가 커밋하려다 rollback-only 표시를 확인하고, **전부 롤백**한 뒤 `UnexpectedRollbackException`을 던진다. ③에서 기록한 실패 정보도 함께 사라진다.
7. 스케줄러의 반복문에는 예외 처리가 없어서, 이 예외가 `run()` 밖으로 나간다. 같은 실행에서 뒤에 남은 이벤트가 있었다면 처리되지 않는다.

두 트랜잭션의 흐름을 그리면 아래와 같다.

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as MySQL
    participant B as 트랜잭션 B

    A->>DB: SELECT 출고 WHERE order_id = 1
    B->>DB: SELECT 출고 WHERE order_id = 1
    DB-->>A: 없음
    DB-->>B: 없음
    A->>DB: INSERT 출고 (order_id = 1)
    B->>DB: INSERT 출고 (order_id = 1)
    Note over B,DB: A가 끝날 때까지 대기
    A->>DB: COMMIT
    DB-->>B: Duplicate entry 예외
    Note over B: save()의 트랜잭션 경계를 지나며<br/>rollback-only 표시
    Note over B: catch에서 예외를 잡고 정상 return
    B->>DB: COMMIT 시도 → 전체 ROLLBACK
    Note over B: UnexpectedRollbackException
```

### 덧붙여: 예외 이후의 세션 상태

rollback-only 표시가 없었다고 해도 문제는 남는다. Hibernate는 SQL 예외가 발생한 세션을 복구할 수 없는 상태로 보고, 트랜잭션을 롤백하고 세션을 버리라고 안내한다. 같은 트랜잭션과 영속성 컨텍스트에서 이벤트 상태를 이어서 갱신하는 구조 자체가 안전하지 않았다.

## 5. 기존 테스트가 놓친 것

출고 생성 실패에 대한 테스트는 이미 있었고 통과하고 있었다. 그 테스트는 `@MockitoSpyBean`으로 서비스를 감싸고, `createShipment()`가 비즈니스 예외를 **직접** 던지게 했다.

```java
willThrow(new BusinessException(ErrorCode.WAREHOUSE_SUSPENDED))
        .given(shipmentService).createShipment(orderId);
```

이 예외는 리포지토리를 거치지 않고 던져지므로 트랜잭션 경계를 지나지 않는다. rollback-only 표시가 생기지 않으니 `catch`에서 잡고 실패를 기록하는 흐름이 정상적으로 동작했다.

실제 DB 예외처럼 **리포지토리 프록시 안에서 발생하는 실패**는 다른 경로를 탄다. 예외를 흉내 낸 테스트는 예외가 어디서 발생하는지까지는 재현하지 못했다.

## 정리

- 확인 후 insert하는 코드는 동시 요청에서 확인을 함께 통과할 수 있다. 출고 중복은 유니크 제약이 막고 있었다.
- 참여한 트랜잭션의 경계를 런타임 예외가 빠져나가면 바깥 트랜잭션이 rollback-only가 된다. 이후에 `catch`로 잡아도 커밋은 실패한다.
- 자기 호출이라 적용되지 않는 `@Transactional`이 있는 한편, 리포지토리처럼 보이지 않는 곳에서 적용되는 `@Transactional`도 있다.
- 예외를 흉내 내는 테스트와 실제 예외 경로는 다를 수 있다.

다음 글에서는 경합을 insert 전에 막는 방법(`SELECT ... FOR UPDATE`, 조건부 UPDATE, 낙관적 락)과 실패를 이벤트 갱신에서 분리하는 방법을 비교한다. 그리고 처음에는 두 방법을 함께 쓰려다 하나만 선택하게 된 과정과, 적용 결과를 정리한다.
