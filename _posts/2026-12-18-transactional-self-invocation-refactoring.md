---
title: "적용되지 않던 @Transactional이 리팩토링 후 동작을 바꾼 이유"
description: "this로 호출해 적용되지 않던 @Transactional이, 클래스를 나누는 리팩토링 뒤 실패 기록을 지우게 된 과정과 Spring 트랜잭션의 동작 원리, 이를 잡은 테스트와 놓친 테스트를 정리합니다."
date: 2026-12-18 01:00:00 +0900
categories: ["[개인 프로젝트] OMS + WMS", "99. 개인 복기 노트"]
tags: [java, spring, transaction, test, refactoring]
mermaid: true
---

> 이 글은 작성자가 개인적으로 복기하기 위한 기록입니다. 본문은 대부분 LLM이 작성했습니다.
{: .prompt-info }

## 한 줄 요약

같은 클래스 안에서 `this`로 호출해 **적용되지 않던** `@Transactional`이, 클래스를 나누자 처음으로 적용됐다. 그러자 업무 예외가 바깥 트랜잭션을 rollback-only로 만들어, `catch`에서 남긴 실패 기록까지 롤백됐다. 기존 코드는 어노테이션이 동작하지 않았기 때문에 의도대로 동작하고 있었다.

## 1. 원래 불안했던 것

[oms-wms-lab]({% post_url 2026-11-10-oms-wms-lab-introduction %})의 출고 아웃박스 처리에서, `ShipmentService`는 이벤트 처리 흐름과 출고 생성을 함께 갖고 있었다.

```java
@Service
@Transactional(readOnly = true)
public class ShipmentService {

    @Transactional
    public void createShipmentFromEvent(Long eventId, LocalDateTime evaluationTime) {
        OutboxEvent event = outboxEventJpaRepository.findByIdWithLock(eventId).orElseThrow(...);
        // 재시도 대기·상태·한도 확인, 시도 횟수 증가, payload 해석, 중복 확인 ...

        try {
            createShipment(orderId);            // this.createShipment()
        } catch (Exception e) {
            event.recordFailure(LocalDateTime.now(clock));  // 시도 횟수·실패 시각 기록
            return;
        }
        event.markProcessed(LocalDateTime.now(clock));
    }

    @Transactional                              // 여기서는 적용되지 않는다
    public void createShipment(Long orderId) {
        Warehouse warehouse = warehouseRepository.findById(defaultWarehouseId).orElseThrow(...);
        if (warehouse.getStatus() == WarehouseStatus.SUSPENDED) {
            throw new BusinessException(ErrorCode.WAREHOUSE_SUSPENDED);
        }
        shipmentJpaRepository.save(new Shipment(orderId, warehouse.getId()));
    }
}
```

`createShipment`의 `@Transactional`은 `createShipmentFromEvent` 안에서 `this`로 불릴 때 프록시를 거치지 않아 아무 효과가 없다. 의미가 있는 건 테스트 헬퍼처럼 바깥에서 직접 부를 때뿐이다. 이전 리팩토링 목록에 "동작은 맞지만 오해하기 쉽다"고 적어 두고 **인지만 하고 넘어갔다.** 붙어 있는데 동작하지 않는 어노테이션이라, 누군가 구조를 바꾸면 갑자기 동작할 수 있다는 점이 찜찜했다.

자기 호출 자체는 [스케줄러 트랜잭션 경계 글]({% post_url 2026-12-07-outbox-scheduler-transaction-boundary %})의 "주의할 점"에서 이미 다뤘다. 이번에는 그 반대 방향, 즉 **적용되지 않던 어노테이션이 적용되기 시작할 때** 생기는 일이다.

## 2. 리팩토링에서 문제로 드러나다

4단계(두 번째 창고, 분할 출고)를 시작하기 전에, 이벤트 처리 흐름을 별도 클래스로 떼어 내는 리팩토링을 했다. 출고 생성 로직이 바뀌어도 이벤트 처리 코드는 그대로 두기 위해서다.

```java
@Component
public class ShipmentEventProcessor {

    private final ShipmentService shipmentService;

    @Transactional
    public void createShipmentFromEvent(Long eventId, LocalDateTime evaluationTime) {
        // 흐름은 그대로, 출고 생성만 다른 빈을 통해 호출
        try {
            shipmentService.createShipment(orderId);   // 이제 프록시를 거친다
        } catch (Exception e) {
            event.recordFailure(LocalDateTime.now(clock));
            return;
        }
        ...
    }
}
```

흐름은 한 줄도 바꾸지 않고 옮겼다. 그런데 전체 테스트 55개 중 1개가 실패했다.

```text
PaymentApiTest > 창고가_중지돼있어도_결제가_완료된다() FAILED
  expected: 1
   but was: 0        // 이벤트의 시도 횟수
```

```text
ERROR c.s.o.shipment.ShipmentEventProcessor : 출고 생성 이벤트 처리 실패: eventId=1, orderId=1
ERROR c.s.omswms.shipment.ShipmentScheduler : 출고 생성 이벤트 처리 도중 오류 발생: eventId=1
org.springframework.transaction.UnexpectedRollbackException:
  Transaction silently rolled back because it has been marked as rollback-only
```

`catch`는 동작했는데(첫 번째 로그), 커밋 단계에서 전체가 롤백됐다(두 번째 로그).

### 결제는 성공했는데, 진짜 문제일까?

처음에는 "결제가 완료된다"는 테스트 이름의 목적은 달성했으니 테스트가 과하게 검증하는 것 아닌가 싶었다. 실제로 결제 트랜잭션은 이미 커밋된 뒤라 영향이 없었다. 롤백이 테스트 메서드까지 올라온 것도 아니었다. 이 테스트에는 `@Transactional`이 없고, 예외는 스케줄러 반복문의 `catch`에서 로그로 끝났다.

하지만 실패한 단언은 3단계에서 정한 **재시도 정책**을 검증하고 있었다. 운영에 대입하면 이렇게 된다.

- 창고가 출고 중지인 동안 이벤트는 `PENDING`, 시도 횟수 0, 마지막 실패 시각 없음으로 남는다.
- 다음 실행(10초 후)에 같은 이벤트를 다시 시도하고, 또 롤백된다.
- 10분 재시도 간격과 6회 한도가 적용되지 않는다. `FAILED`로 바뀌지 않고, 창고가 중지된 내내 10초마다 재시도와 에러 로그가 반복된다.

테스트 위치가 어색할 수는 있어도, 실패 자체는 진짜 회귀였다.

## 3. 원리: 참여는 하는데, 롤백 의견도 낸다

### 프록시와 자기 호출

Spring의 기본 방식(프록시 모드)에서 `@Transactional`은 빈을 감싼 프록시의 `TransactionInterceptor`가 처리한다. 그래서 **프록시를 거쳐 들어온 호출만** 가로챈다. 객체 안에서 `this.method()`로 부르면 프록시를 거치지 않으므로, 어노테이션이 붙어 있어도 트랜잭션 처리가 일어나지 않는다.

### `REQUIRED`의 "참여"가 의미하는 것

`@Transactional`의 기본 전파 속성은 `REQUIRED`다. 이미 트랜잭션이 있으면 새로 만들지 않고 참여한다. 여기서 헷갈렸던 질문이 있었다.

> `createShipment`는 어차피 기존 트랜잭션에 참여할 뿐인데, 어노테이션이 있든 없든 같은 것 아닌가?

같지 않다. 둘을 나란히 놓으면 이렇다.

| | 어노테이션 없음(또는 `this` 호출) | 어노테이션 있음 + 프록시 경유 |
|---|---|---|
| 실행되는 트랜잭션 | 같은 스레드라 바깥 트랜잭션의 커넥션·영속성 컨텍스트를 그대로 쓴다 | 같은 물리 트랜잭션에 **참여하는 논리 트랜잭션**이 하나 생긴다 |
| 예외가 났을 때 | 트랜잭션 쪽에서 판단하는 주체가 없다. 그냥 자바 예외로 위로 전달된다 | 인터셉터가 롤백 규칙을 적용한다. 런타임 예외는 기본적으로 롤백 대상이다 |
| 롤백 결정 | 바깥 트랜잭션을 연 쪽이 정한다 | 참여자는 직접 롤백할 수 없으므로, 공유하는 물리 트랜잭션에 **rollback-only 표시**를 남긴다 |
| 바깥에서 `catch`로 잡으면 | 정상 커밋 | 표시는 지워지지 않는다. 커밋 시점에 전체 롤백 + `UnexpectedRollbackException` |

참여자가 실패하면 전체를 rollback-only로 만드는 것은 트랜잭션 매니저의 `globalRollbackOnParticipationFailure` 설정이고, 기본값이 `true`다. 바깥 쪽은 롤백을 요청한 적이 없는데 롤백됐으므로, 커밋했다고 착각하지 않도록 "예상치 못한 롤백" 예외를 던진다.

정리하면, **같은 물리 트랜잭션에 참여하기 때문에** 안쪽 메서드의 롤백 의견이 바깥 전체에 적용되고, 바깥에서는 그 의견을 되돌릴 수 없다.

```mermaid
sequenceDiagram
    participant S as 스케줄러
    participant P as ShipmentEventProcessor 프록시
    participant SV as ShipmentService 프록시
    participant TX as 물리 트랜잭션

    S->>P: createShipmentFromEvent()
    P->>TX: 트랜잭션 시작
    P->>SV: createShipment()
    SV->>TX: 기존 트랜잭션에 참여
    Note over SV: BusinessException 발생
    SV->>TX: rollback-only 표시
    SV-->>P: 예외 전달
    Note over P: catch에서 recordFailure() 후 정상 return
    P->>TX: 커밋 시도
    TX-->>P: rollback-only → 전체 롤백
    P-->>S: UnexpectedRollbackException
```

## 4. 해결: 리팩토링은 동작을 보존한다

이 작업은 "외부 동작은 바뀌지 않는다"를 완료 기준으로 잡은 리팩토링이었다. 그래서 분리 전과 같은 상태로 되돌리는 방법을 골랐다.

```diff
 @Service
-@Transactional(readOnly = true)
 public class ShipmentService {

-    @Transactional
     public void createShipment(Long orderId) { ... }

+    @Transactional(readOnly = true)
     public ShipmentResponse getShipment(Long id) { ... }

+    @Transactional(readOnly = true)
     public ShipmentResponse getShipmentByOrderId(Long orderId) { ... }

+    @Transactional(readOnly = true)
     public boolean hasShipmentOf(Long orderId) { ... }
```

- `createShipment`에서 `@Transactional`을 뺐다. 이제 호출한 쪽 트랜잭션 안에서 그냥 실행되고, 예외에 롤백 표시를 하지 않는다.
- **메서드 어노테이션만 지우면 해결되지 않는다.** 클래스 수준의 `@Transactional(readOnly = true)`가 남아 있으면 인터셉터가 그대로 끼어든다. 그래서 클래스 수준 설정을 조회 메서드 각각으로 내렸다.
- 덕분에 "붙어 있지만 동작하지 않는 어노테이션"이라는 찜찜함도 함께 사라졌다.

버린 대안도 있다.

- **`noRollbackFor = BusinessException.class`**: 업무 예외는 해결되지만, 다른 런타임 예외는 여전히 rollback-only를 만든다. "모든 실패에 같은 재시도 정책을 적용한다"는 3단계 결정과 어긋난다.
- **실패를 별도 트랜잭션에서 기록하기**: 리포지토리 안 DB 예외까지 근본적으로 해결하는 방향이다. 하지만 동작이 바뀌는 정책 변경이라 리팩토링과 섞지 않고 별도 이슈로 나눴다. 참고로 처리기 안에서 실패 기록만 `REQUIRES_NEW`로 빼는 방법은 쓸 수 없다. 바깥 트랜잭션이 이벤트 행을 `SELECT ... FOR UPDATE`로 잠근 채 멈춰 있어서, 새 트랜잭션이 같은 행을 수정하려다 락 대기에 걸린다.

## 5. 잡은 테스트, 놓친 테스트

같은 실패 경로를 검증하는 테스트가 둘 있었는데, 하나만 회귀를 잡았다.

### 잡은 테스트: `PaymentApiTest`

- 창고 상태를 API로 실제로 `SUSPENDED`로 바꾸고, 결제 → 스케줄러 실행 순서로 진행한다.
- 테스트 메서드에 `@Transactional`이 없다. 처리기가 자기 트랜잭션을 직접 열고 직접 커밋한다.
- 그래서 운영과 똑같이 커밋 시점의 롤백이 일어났고, 시도 횟수 0이 그대로 드러났다.

### 놓친 테스트: `ShipmentSchedulerFailTest`

- `@MockitoSpyBean`으로 `ShipmentService`를 감싸고, `createShipment`가 예외를 던지도록 스텁한다.
- 테스트 메서드에 `@Transactional`이 붙어 있다.

처음에는 "스텁으로 던진 예외는 트랜잭션 프록시를 거치지 않아서"라고 추정했다. [아웃박스 동시 처리 1편]({% post_url 2026-12-10-outbox-concurrency-1-unexpected-rollback %})에서도 비슷한 설명을 했다(그때는 `this` 호출이라 실제로 프록시를 거치지 않았다). 그런데 Spring 문서를 확인해 보니, `@MockitoSpyBean`은 원본 빈을 감싼 스파이를 만들고, `@Transactional` 같은 AOP 프록시는 **그 스파이를 다시 감싼다**(프록시 → 스파이 → 원본). 그렇다면 스텁 예외도 인터셉터를 지나가야 한다.

그래서 코드를 잠시 바꿔 직접 확인했다(`첫_시도가_실패하면_실패_시각과_시도_횟수를_기록한다` 한 개로 실험).

| `createShipment` | 테스트 메서드 `@Transactional` | 결과 | `UnexpectedRollbackException` 로그 |
|---|---|---|---|
| 분리 직후(어노테이션 있음) | 있음 | 통과 | 없음 |
| 분리 직후(어노테이션 있음) | 없음 | **실패** (실패 시각 `null`) | 있음 |
| 해결 후(어노테이션 없음) | 없음 | 통과 | 없음 |

스텁 예외도 rollback-only를 만들고 있었다. 회귀를 가린 것은 **테스트 메서드의 `@Transactional`**이었다.

- 테스트가 트랜잭션을 먼저 열어 두었기 때문에, 처리기의 `@Transactional`은 새 트랜잭션을 시작하지 않고 테스트 트랜잭션에 **참여**한다.
- 참여자는 실제로 커밋하지 않는다. 그래서 커밋 시점에 터져야 할 `UnexpectedRollbackException`이 처리기에서 나지 않았다.
- 테스트는 같은 트랜잭션·영속성 컨텍스트 안에서 이벤트를 다시 읽으므로, 메모리에 반영된 시도 횟수와 실패 시각이 그대로 보인다. 그 트랜잭션은 테스트가 끝날 때 어차피 롤백된다.

즉 이 테스트는 "실패를 기록하는 코드가 호출되는가"는 확인했지만, "그 기록이 커밋되는가"는 확인할 수 없는 구조였다.

## 정리

- 동작하지 않는 `@Transactional`은 무해한 게 아니라 **잠복해 있는 것**이다. 구조가 바뀌면 동작하기 시작하고, 동작이 바뀐다.
- `REQUIRED`의 참여는 "같은 트랜잭션을 쓴다"는 것과 함께 "롤백 의견을 낼 수 있다"는 뜻이다. 참여자가 런타임 예외로 빠져나가면 바깥에서 잡아도 커밋은 실패한다.
- 클래스 수준 `@Transactional`도 같은 역할을 한다. 메서드 어노테이션만 지워서는 해결되지 않는다.
- 커밋 결과를 검증해야 하는 테스트에 `@Transactional`을 붙이면, 커밋 시점에 일어나는 일을 볼 수 없다.
- 설명이 그럴듯해도 추정은 추정이다. 문서와 맞지 않으면 직접 실험해서 확인한다.

## 남은 점

- 리포지토리 안 DB 예외로 실패 기록이 사라지는 문제는 그대로다. 실패를 별도 트랜잭션에서 기록하는 방향으로 별도 이슈에서 다룬다.
- `ShipmentSchedulerFailTest`의 스텁 기반 테스트들은 여전히 테스트 트랜잭션 안에서 돈다. 커밋까지 확인하는 테스트는 지금 `PaymentApiTest` 하나뿐이다.

## 참고

- [Spring Framework — Using @Transactional (프록시 모드와 자기 호출)](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework — Transaction Propagation (REQUIRED와 UnexpectedRollbackException)](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring Framework — Rolling Back a Declarative Transaction (기본 롤백 규칙)](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [Spring Framework — @MockitoBean and @MockitoSpyBean (프록시된 빈의 스파이)](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-mockitobean.html)
- [AbstractPlatformTransactionManager — setGlobalRollbackOnParticipationFailure](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/AbstractPlatformTransactionManager.html)
