---
title: "아웃박스 동시 처리에서 출고 중복 막기 (2) — 경합을 막는 방법 비교"
description: "같은 아웃박스 이벤트를 여러 릴레이가 동시에 처리할 때, 경합을 insert 전에 막는 방법과 insert 실패를 받아들이는 방법을 비교합니다."
date: 2026-12-10 12:02:00 +0900
categories: ["[개인 프로젝트] OMS + WMS", "99. 개인 복기 노트"]
tags: [outbox, spring, transaction, concurrency, mysql, lock]
mermaid: true
---

> 이 시리즈는 작성자가 개인적으로 복기하기 위한 기록입니다. 본문은 대부분 LLM이 작성했습니다.
{: .prompt-info }

## 시리즈 목차

**아웃박스 동시 처리에서 출고 중복 막기**

- [0편: 이 고민이 생긴 흐름]({% post_url 2026-12-10-outbox-concurrency-0-background %})
- [1편: 예외를 잡았는데 왜 롤백될까]({% post_url 2026-12-10-outbox-concurrency-1-unexpected-rollback %})
- **2편: 경합을 막는 방법 비교 (현재 글)**

## 이 글의 방향

같은 주문의 출고를 동시에 만들려는 요청을 **insert 전에 막을까**, 아니면 insert 실패를 **받아들이고 안전하게 처리할까**?

1편에서는 여러 릴레이가 같은 아웃박스 이벤트를 동시에 처리할 때 `UnexpectedRollbackException`이 발생한 원인을 추적했다. 원인은 두 갈래였다.

- **경합** — 여러 트랜잭션이 동시에 "출고 없음"을 확인하고 insert했다.
- **오염된 트랜잭션** — 유니크 제약 위반 예외가 리포지토리의 트랜잭션 경계를 지나며 이벤트 처리 트랜잭션 전체를 rollback-only로 만들었다.

이 글에서는 두 문제를 푸는 방법들을 이론적 배경과 함께 정리하고, 장단점을 비교한다.

## 1. 지켜야 할 조건

방법을 비교하기 전에, 정해 둔 정책을 다시 적어 둔다.

- 여러 릴레이가 같은 이벤트의 처리를 시도하는 것은 허용한다.
- 출고는 하나만 생성되어야 한다.
- 출고 생성이 성공해 `PROCESSED`가 저장된 뒤에 도착한 중복·실패 결과는 이벤트를 갱신하지 않는다.
- 한 이벤트의 처리에서 예외가 발생해도 같은 실행의 나머지 이벤트는 계속 처리한다.
- 경합으로 인한 실패는 예상된 상황으로 보고 낮은 로그 수준으로 남긴다.

## 2. 이론적 배경: InnoDB의 두 가지 읽기

### 일관된 읽기 (consistent read)

일반 `SELECT`는 잠금을 걸지 않고 **스냅샷**을 읽는다. 기본 격리 수준 `REPEATABLE READ`에서는 트랜잭션에서 처음 읽은 시점의 스냅샷을 계속 사용한다. 다른 트랜잭션이 아직 커밋하지 않은 행은 보이지 않는다.

1편에서 여러 트랜잭션이 동시에 "출고 없음"을 받은 이유다. 확인과 insert 사이에 다른 트랜잭션이 끼어드는 것을 막아 주지 않는다.

### 잠금 읽기 (locking read)

`SELECT ... FOR UPDATE`는 스냅샷이 아니라 **커밋된 최신 값**을 읽고, 읽은 행에 배타 잠금을 건다. 다른 트랜잭션이 같은 행을 잠그거나 수정하려 하면 잠금이 풀릴 때까지 기다린다.

### 없는 행을 잠그면: 갭 락

잠금은 행이 있어야 걸 수 있다. 조건에 맞는 행이 없으면 InnoDB는 그 값이 들어갈 **인덱스 구간**에 갭 락(gap lock)을 건다.

갭 락은 다른 트랜잭션의 insert를 막는 용도이고, **갭 락끼리는 서로 충돌하지 않는다.** 그래서 두 트랜잭션이 같은 구간에 갭 락을 동시에 잡을 수 있다. 이후 둘 다 그 구간에 insert하려 하면, 각자 상대의 갭 락에 막혀 데드락이 생긴다.

이 성질 때문에 "출고가 없으면 만든다"를 출고 행의 `FOR UPDATE`로 막으려는 방법은 기대대로 동작하지 않는다.

## 3. 경합을 insert 전에 막는 방법

### 방법 A. 아웃박스 이벤트 행을 잠근다

출고 행은 아직 없지만, **이벤트 행은 이미 있다.** 이벤트를 다시 조회할 때 잠금 읽기를 사용하면, 같은 이벤트를 처리하려는 트랜잭션들이 줄을 서게 된다.

```java
public interface OutboxEventRepository extends JpaRepository<OutboxEvent, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE) // SELECT ... FOR UPDATE
    @Query("select e from OutboxEvent e where e.id = :id")
    Optional<OutboxEvent> findByIdForUpdate(Long id);
}
```

```mermaid
sequenceDiagram
    participant A as 트랜잭션 A
    participant DB as MySQL
    participant B as 트랜잭션 B

    A->>DB: SELECT 이벤트 FOR UPDATE
    DB-->>A: PENDING (잠금 획득)
    B->>DB: SELECT 이벤트 FOR UPDATE
    Note over B,DB: A가 끝날 때까지 대기
    A->>DB: INSERT 출고, 이벤트 PROCESSED
    A->>DB: COMMIT (잠금 해제)
    DB-->>B: PROCESSED (최신 값)
    Note over B: 상태 검사에서 처리 종료
```

- **장점**
  - 이미 있는 행을 잠그므로 갭 락 문제가 없다.
  - 잠금을 얻은 뒤 최신 상태를 읽으므로, 뒤에 온 트랜잭션은 상태 검사에서 자연스럽게 빠진다.
  - 이벤트 한 건 = 트랜잭션 하나라는 기존 구조를 거의 그대로 유지한다.
- **단점**
  - 출고를 생성하는 동안 잠금을 쥐고 있다. 출고 생성이 느려지면 같은 이벤트를 집은 다른 릴레이도 그만큼 기다리고, 커넥션도 그동안 묶인다.
  - 대기가 길어지면 `innodb_lock_wait_timeout`(기본 50초)에 걸려 실패할 수 있다.
- **보완: `SKIP LOCKED`**
  - MySQL 8부터 `FOR UPDATE SKIP LOCKED`로 이미 잠긴 행을 기다리지 않고 건너뛸 수 있다. 다른 릴레이가 처리 중인 이벤트는 넘기고 다음 이벤트로 간다.
  - JPA 표준 API에는 없어서, Hibernate의 잠금 힌트나 네이티브 쿼리로 사용한다.

### 방법 B. 조건부 UPDATE로 선점한다

잠금 읽기 대신, 상태를 바꾸는 UPDATE 한 문장으로 처리 권한을 가져간다.

```sql
UPDATE outbox_event
   SET status = 'PROCESSING'
 WHERE id = ? AND status = 'PENDING';
```

영향받은 행이 1이면 내가 선점한 것이고, 0이면 다른 릴레이가 먼저 가져간 것이다. 선점은 짧은 트랜잭션으로 커밋하고, 출고 생성은 그 뒤에 진행한다.

- **장점**
  - 잠금을 출고 생성 내내 쥐고 있지 않는다.
  - 선점에 실패한 릴레이는 기다리지 않고 바로 다음 이벤트로 넘어간다.
- **단점**
  - `PROCESSING`이라는 상태가 새로 생긴다. 선점한 프로세스가 출고를 만들기 전에 죽으면 이벤트가 `PROCESSING`에 멈춘다.
  - 이를 되살리려면 선점 시각과 만료 시간(리스)을 두고, 만료된 이벤트를 다시 `PENDING`으로 돌리는 규칙이 필요하다. 프로세스 중단을 재시도 횟수에 어떻게 반영할지도 다시 정해야 한다. 이 주제는 [재시도 한도 글]({% post_url 2026-12-03-outbox-retry-attempts %})에서 다뤘다.

### 방법 C. 낙관적 락 (`@Version`)

이벤트에 버전 컬럼을 두면, 같은 이벤트를 동시에 갱신할 때 나중에 커밋하는 쪽이 충돌 예외를 받는다.

```java
@Entity
public class OutboxEvent {
    @Version
    private Long version;
}
```

- **장점**: 잠금 대기가 없고, 충돌이 드문 상황에서는 비용이 가장 적다.
- **단점**
  - 충돌은 이벤트를 UPDATE하는 **flush·커밋 시점**에 감지된다. insert 전에 막는 방법이 아니다.
  - 이 프로젝트에서는 출고 ID가 `IDENTITY` 방식이라 `save()` 시점에 INSERT가 먼저 나간다. 낙관적 락 충돌보다 유니크 제약 위반이 먼저 발생할 수 있다.
  - 패자는 결국 예외로 롤백되므로, 1편의 "오염된 트랜잭션" 문제는 그대로 남는다.

### 방법 D. 애플리케이션 밖의 락

MySQL의 `GET_LOCK()` 같은 네임드 락이나 Redis 분산 락으로 이벤트 ID 단위의 임계 구역을 만든다.

- **장점**: DB 행 잠금과 무관하게 임의의 단위로 잠글 수 있다.
- **단점**
  - `GET_LOCK()`은 커넥션 단위라, 락을 잡은 커넥션과 트랜잭션의 커넥션을 맞춰야 한다.
  - 분산 락은 별도 인프라와 만료·재진입 처리가 필요하다.
  - DB 하나를 쓰는 구조에서는 방법 A·B로 충분해 과한 편이다.

## 4. insert 실패를 받아들이는 방법

경합은 그대로 두고, **유니크 제약을 중복 판정 수단**으로 쓰는 방향이다. 이때 풀어야 할 것은 1편의 "오염된 트랜잭션"이다.

### 방법 E. 출고 생성을 별도 트랜잭션으로 분리한다

출고 생성을 다른 빈으로 옮기고 `REQUIRES_NEW`로 새 트랜잭션에서 실행한다.

```java
@Service
public class ShipmentCreator {

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void create(Long orderId) {
        shipmentRepository.save(new Shipment(orderId));
    }
}
```

- 유니크 제약 위반은 안쪽 트랜잭션만 롤백시키고, 바깥 이벤트 트랜잭션은 rollback-only가 되지 않는다.
- 새 트랜잭션은 영속성 컨텍스트도 따로 쓰므로, 예외가 난 세션으로 이벤트를 갱신하는 문제도 피한다.
- 바깥에서 `DataIntegrityViolationException`을 받으면 "다른 릴레이가 이미 만들었다"로 판단해 중복 처리로 넘길 수 있다.
- **주의할 점**
  - 이벤트 한 건에 커넥션 두 개를 동시에 쓴다. 커넥션 풀이 작으면 고갈될 수 있다. 특히 방법 A와 함께 쓰면, 잠금을 쥔 트랜잭션이 안쪽 트랜잭션용 커넥션을 기다리는 동안 잠금을 기다리는 다른 트랜잭션들이 풀을 채우고 있어 서로 막힐 수 있다.
  - 출고는 커밋됐는데 바깥 트랜잭션이 실패하면 이벤트가 `PENDING`으로 남는다. 다음 실행에서 중복 확인으로 정리되는지 확인해야 한다.
  - `DataIntegrityViolationException`은 유니크 제약 외의 위반에서도 발생한다. 어떤 제약 위반인지 구분하지 않으면 다른 오류를 중복으로 오인할 수 있다.

### 방법 F. 실패한 트랜잭션은 버리고, 새 트랜잭션에서 결과를 기록한다

이벤트 처리 트랜잭션이 롤백되면 호출한 쪽(스케줄러)에서 예외를 받는다. 그다음 새 트랜잭션을 열어 이벤트를 다시 조회하고 상태를 판단한다.

- 실패한 세션을 재사용하지 않으므로 Hibernate 세션 상태 문제가 없다.
- 다만 "왜 실패했는가"를 바깥에서 다시 판단해야 하고, 그 사이에 다른 릴레이가 상태를 바꿨을 수 있어 재판단 로직이 복잡해진다.

## 5. 방법 비교

| 방법 | insert 전에 막음 | 잠금 유지 시간 | 기존 구조 변경 | 새로 생기는 문제 |
|---|---|---|---|---|
| A. 이벤트 행 `FOR UPDATE` | O | 처리하는 동안 | 작음 | 대기 시간, `SKIP LOCKED` 여부 |
| B. 조건부 UPDATE 선점 | O | 짧음 | 중간 (상태 추가) | `PROCESSING` 복구 규칙 |
| C. `@Version` | X | 없음 | 작음 | 오염된 트랜잭션은 그대로 |
| D. 네임드·분산 락 | O | 처리하는 동안 | 중간 | 커넥션 정합성, 인프라 |
| E. `REQUIRES_NEW` 분리 | X | 없음 | 중간 | 커넥션 2개, 부분 커밋 |
| F. 실패 후 새 트랜잭션에서 기록 | X | 없음 | 중간 | 재판단 로직 |

어느 방법을 고르든 **유니크 제약은 마지막 안전장치로 남긴다.** 애플리케이션 로직에 빈틈이 있어도 출고가 두 개 생기는 일은 DB가 막는다.

## 6. 방법과 별개로 필요한 것

### 반복문에서 이벤트 단위로 예외를 격리한다

1편에서 예외가 스케줄러의 반복문 밖으로 나가, 같은 실행의 나머지 이벤트가 처리되지 않을 수 있었다. 어떤 방법을 선택하든 이벤트 한 건의 실패가 다른 이벤트로 번지지 않게 해야 한다.

### 경합과 장애의 로그를 구분한다

경합은 여러 릴레이를 둔 이상 정상적으로 일어나는 일이다. 이를 `ERROR`로 남기면 실제 장애 로그가 묻힌다. 경합으로 판단한 경우와 예상하지 못한 실패를 구분해 로그 수준을 나눈다.

### 실제 예외 경로로 테스트한다

1편에서 spy로 흉내 낸 예외는 리포지토리 프록시를 거치지 않아 실제 경로를 검증하지 못했다. 동시성 테스트처럼 실제 DB 예외를 발생시키는 테스트를 함께 둔다.

## 7. 선택과 적용 결과

### 처음 계획: A와 E를 함께

처음에는 두 방법을 각각 다른 목적으로 적용하려고 했다. A로 같은 이벤트의 경합을 막고, E로 출고 생성 중 발생한 DB 예외가 이벤트 트랜잭션을 오염시키지 않게 한다는 계획이었다. A만으로는 리포지토리 안에서 발생하는 다른 DB 예외(잠금 대기 시간 초과, 데드락 등)에 여전히 rollback-only가 생기기 때문이다.

### 다시 본 것: 출고와 이벤트 완료는 함께 커밋되어야 한다

E를 적용하기 전에 구조를 다시 봤다. 출고 생성과 이벤트의 `PROCESSED` 전환이 같은 트랜잭션에 있다는 것은, "출고가 있으면 이벤트는 완료"라는 관계가 항상 지켜진다는 뜻이다. E는 이 관계를 깨뜨린다. 출고만 먼저 커밋되고 바깥 트랜잭션이 실패하면, 출고는 있는데 이벤트는 `PENDING`인 상태가 생기고 그 정리를 다음 재처리의 중복 확인에 맡겨야 한다. 앞에서 본 커넥션 풀 문제도 있었다.

또 A를 적용하고 나면 E가 대비하려던 유니크 위반 자체가 거의 생기지 않았다. 코드를 확인해 보니 출고를 만드는 경로는 아웃박스 이벤트 처리 하나뿐이고, 결제 테이블의 유니크 제약 때문에 주문당 이벤트도 하나였다. 같은 이벤트끼리의 경쟁은 A가 줄을 세우므로, 출고 유니크 위반은 현재 구조에서 사실상 일어나지 않는다.

그래서 E는 적용하지 않고 A만으로 동시 처리 문제를 해결하기로 했다.

### 최종 선택

- **A. 이벤트 행 잠금 조회** — 이벤트를 다시 조회하는 쿼리를 잠금 조회로 바꿨다.

  ```java
  @Lock(LockModeType.PESSIMISTIC_WRITE)
  @Query("select e from OutboxEvent e where e.id = :eventId")
  Optional<OutboxEvent> findByIdWithLock(Long eventId);
  ```

- **유니크 제약은 그대로** — 마지막 안전장치로 남긴다.

버린 대안과 이유는 아래와 같다.

| 방법 | 버린 이유 |
|---|---|
| 출고 행 `FOR UPDATE` | 아직 없는 행이라 갭 락이 걸리고, 갭 락끼리는 충돌하지 않아 데드락 위험이 있다 |
| B. 조건부 UPDATE 선점 | `PROCESSING` 상태의 복구 규칙(리스, 재시도 횟수)을 새로 설계해야 한다 |
| C. `@Version` | 충돌 감지가 insert 이후라 경합을 막지 못한다 |
| D. 네임드·분산 락 | DB 하나를 쓰는 구조에서는 과하다 |
| E. `REQUIRES_NEW` 분리 | 출고와 이벤트 완료의 원자성이 깨지고, A와 함께 쓰면 커넥션 풀이 막힐 수 있다 |

B, C, D는 검토만 했고 직접 적용해 보지는 않았다.

### 결과

같은 `PENDING` 이벤트 하나를 10개 스레드가 동시에 처리하는 테스트로 확인했다.

| | 적용 전 | 적용 후 |
|---|---|---|
| 테스트 결과 | 3회 실행 모두 실패 (`UnexpectedRollbackException`) | 5회 실행 모두 통과 |
| `Duplicate entry` 로그 | 실행당 9건 | 0건 |
| 출고 insert | 10개 스레드가 시도 | 1회 |

적용 후 SQL 로그에는 이벤트 잠금 조회가 10번, 출고 insert가 한 번 찍혔다. 10개 스레드가 모두 잠금 조회를 거쳤고, 먼저 잠금을 얻은 한 스레드만 출고를 만들었다. 나머지는 잠금을 얻은 뒤 `PROCESSED`를 읽고 처리를 끝냈다. 기존 테스트 26개도 모두 통과했다.


A를 적용한 뒤로는 경합에서 진 트랜잭션이 예외 없이 상태 검사에서 빠진다. 그래서 "경합으로 인한 실패는 낮은 로그 수준으로 남긴다"는 정책은 적용될 상황 자체가 없어졌다.

### 동시성 테스트로 드러난 별개의 문제

1편에서 추적한 원인 중 rollback-only는 사실 동시성과 무관하다. 출고 생성 중 리포지토리 안에서 DB 예외가 나면, 스레드가 하나여도 이벤트 트랜잭션 전체가 롤백되고 예외가 스케줄러의 반복문 밖으로 나간다. 같은 실행에서 뒤에 남은 이벤트는 처리되지 않는다. 실패 대응 단계에서 정한 "한 이벤트가 실패해도 나머지 이벤트는 계속 처리한다"를 어기는, 실패 대응의 빈틈이었다.

기존 실패 테스트는 spy로 예외를 직접 던져 이 경로를 거치지 않았기 때문에 드러나지 않았고, 동시성 테스트에서 실제 DB 예외가 발생하면서 처음 보였다. 이 문제는 동시 처리와 분리해 실패 대응의 보완 작업으로 다루기로 했다. 스케줄러의 반복문에서 이벤트 단위로 예외를 잡는다. 반복문은 트랜잭션 밖에 있으므로, 여기서 예외를 잡아도 다른 이벤트의 트랜잭션에는 영향이 없다.

먼저 스레드 하나로 이 문제를 재현하는 테스트를 만들었다. 주문 1의 출고를 미리 저장해 두고, 중복 확인만 "출고 없음"을 돌려주게 바꿨다. 그러면 실제 insert가 유니크 제약에 걸린다. 이벤트 두 개를 한 번의 실행으로 처리하고, 이벤트 1은 `PENDING`으로 남고 이벤트 2는 `PROCESSED`가 되는지 확인한다.

```java
@Test
void 한_이벤트의_실패가_다른_이벤트에_영향을_미치지_않는다() {
    // given: 이벤트 1, 2를 PENDING으로 저장
    createShipment(1L);                                       // 주문 1의 출고를 미리 만든다
    when(shipmentService.hasShipmentOf(1L)).thenReturn(false); // 중복 확인을 통과시킨다

    // when
    scheduler.run();

    // then
    assertThat(statusOf(event1)).isEqualTo(PENDING);
    assertThat(statusOf(event2)).isEqualTo(PROCESSED);
}
```

처음에는 리포지토리의 `save()`가 예외를 던지도록 스텁했는데, 이 테스트는 반복문 격리 없이도 문제를 재현하지 못했다. 스텁은 리포지토리의 트랜잭션 경계를 거치기 전에 예외를 던지기 때문에 rollback-only가 생기지 않는다. 서비스의 `catch`가 평범하게 예외를 잡고 끝난다. 1편에서 기존 실패 테스트가 놓친 것과 같은 함정이었다. 그래서 실제 제약 위반을 일으키는 방식으로 바꿨다.

수정 전에는 `run()`에서 `UnexpectedRollbackException`이 나며 테스트가 실패했다. 이어서 반복문에서 이벤트 단위로 예외를 잡았다.

```java
for (OutboxEvent event : events) {
    try {
        shipmentService.createShipmentFromEvent(event.getId(), evaluationTime);
    } catch (Exception e) {
        log.error("출고 생성 이벤트 처리 도중 오류 발생: eventId={}", event.getId(), e);
    }
}
```

수정 후 이 테스트와 기존 테스트를 합친 27개가 모두 통과했다. 이벤트 1의 오류는 `UnexpectedRollbackException` 스택과 함께 로그에 남고, 이벤트 2는 정상 처리된다.

### 남은 위험

- **DB 예외는 재시도 횟수에 반영되지 않는다.** 리포지토리 안에서 DB 예외가 나면 이벤트 트랜잭션 전체가 롤백되므로, 서비스 안에서 기록한 시도 횟수와 실패 시각도 사라진다. 이벤트는 실패 흔적 없이 `PENDING`으로 남아 다음 실행에 바로 재시도되고, 문제가 계속되면 `FAILED`로 넘어가지 않는다. 결과를 저장하기 전에 프로세스가 중단될 때 시도 횟수가 남지 않는 문제([재시도 한도 글]({% post_url 2026-12-03-outbox-retry-attempts %}))와 성격이 같아 함께 후속 과제로 남겼다. 반복문에서 예외를 잡은 뒤 새 트랜잭션에서 실패를 기록하는 방법(F)이 후보다.
- **잠금 대기** — 같은 이벤트의 처리가 잠금으로 직렬화되므로, 출고 생성이 느려지면 같은 이벤트를 잡은 다른 릴레이가 그만큼 기다리며 커넥션을 점유한다. 지금은 같은 DB 안의 짧은 작업이라 영향이 작다. 필요해지면 `SKIP LOCKED`로 기다리지 않고 건너뛰게 할 수 있다.

## 참고 자료

- [MySQL 8.0 Reference Manual — Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)
- [MySQL 8.0 Reference Manual — Locking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html)
- [MySQL 8.0 Reference Manual — InnoDB Locking (Gap Locks)](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [Spring Framework Reference — Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
