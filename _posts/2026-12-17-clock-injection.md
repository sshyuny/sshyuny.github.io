---
title: "LocalDateTime.now() 대신 Clock 주입하기"
description: "아웃박스 이벤트 처리에서 현재 시각을 Clock으로 주입받도록 바꾸고, 테스트에서 시각을 고정해 검증한 과정을 정리합니다."
date: 2026-12-17 11:45:00 +0900
categories: ["[개인 프로젝트] OMS + WMS", "99. 개인 복기 노트"]
tags: [java, spring, test, clock]
---

> 이 글은 작성자가 개인적으로 복기하기 위한 기록입니다. 본문은 대부분 LLM이 작성했습니다.
{: .prompt-info }

## 한 줄 요약

`LocalDateTime.now()`는 시스템 시계에 묶여 있어 테스트가 "지금"을 정할 수 없다. `Clock`을 주입받아 `LocalDateTime.now(clock)`을 쓰면, 운영에서는 시스템 시계를, 테스트에서는 고정 시계를 넣을 수 있다.

## Clock을 쓸 때의 이점

**1. 시각을 정확한 값으로 검증할 수 있다**

시스템 시각을 쓰면 실행할 때마다 값이 달라서 `isNotNull()`, `isAfter(...)` 정도로만 검증하게 된다. 이 검증은 엉뚱한 시각(예: 다른 변수의 값)을 넣어도 통과한다. 시계를 고정하면 `isEqualTo(NOW)`로 "그 시점의 시각이 기록됐다"까지 확인할 수 있다.

**2. 시간에 따라 갈리는 분기를 재현할 수 있다**

"마지막 실패 후 10분이 지나야 재시도" 같은 조건은 현재 시각이 무엇이냐에 따라 결과가 달라진다. 메서드 안에서 `now()`를 직접 부르면 테스트가 그 값을 정할 수 없어, 시각을 인자로 받는 하위 메서드를 따로 호출하는 식으로 우회해야 한다.

**3. 테스트 결과가 실행 시점에 흔들리지 않는다**

자정·월말을 넘기는 순간이나, 테스트에 박아 둔 날짜가 시간이 지나 과거가 되는 경우에도 결과가 같다.

**4. 시각의 출처가 한 곳으로 모인다**

운영 시계는 설정 클래스의 빈 하나에서 나온다. 시간대를 바꾸는 일도 그 한 곳만 고치면 된다.

**비용**

- 시각이 필요한 클래스마다 `Clock`을 주입받아야 한다.
- 일부에만 적용하면 고정 시계와 시스템 시계가 섞인다. 테스트에서 두 값을 비교하는 로직이 생기면 주의해야 한다.

## 내 프로젝트에 적용한 방법

[oms-wms-lab]({% post_url 2026-11-10-oms-wms-lab-introduction %})의 출고 아웃박스 처리에 적용했다.

### 범위

- `ShipmentService.createShipmentFromEvent`에서 처리 완료·실패 시각을 기록하는 4곳
- `ShipmentScheduler.run`에서 재시도 여부 판단 기준 시각(`evaluationTime`)을 얻는 곳

출고 완료 시각, 이벤트 생성 시각, 주문·결제 시각은 이번 범위에서 제외했다. 리팩토링이라 동작은 바꾸지 않았다. "재시도 판단은 실행 시작 시각, 완료·실패 시각은 발생 시점의 현재 시각"이라는 기존 규칙도 그대로다.

### 운영 코드

시스템 시계를 빈으로 등록한다.

```java
@Configuration
public class ClockConfig {

    @Bean
    public Clock clock() {
        return Clock.systemDefaultZone();
    }
}
```

서비스와 스케줄러는 생성자로 주입받아 `now(clock)`을 쓴다.

```java
public class ShipmentScheduler {

    private final Clock clock;

    @Scheduled(fixedRate = 10000)
    public void run() {
        LocalDateTime evaluationTime = LocalDateTime.now(clock);
        processPendingEvents(evaluationTime);
    }
}
```

```java
// ShipmentService.createShipmentFromEvent
event.recordFailure(LocalDateTime.now(clock));
event.markProcessed(LocalDateTime.now(clock));
```

### 테스트 코드

시각을 검증하는 테스트 클래스에만 `@MockitoBean Clock`을 두었다. 동시성 테스트처럼 실제 시계가 필요한 클래스는 그대로 둔다. `LocalDateTime.now(clock)`은 내부에서 `clock.instant()`와 `clock.getZone()`을 부르므로 둘 다 스텁한다.

```java
static void fixClock(Clock clock, LocalDateTime now) {
    ZoneId zone = ZoneId.systemDefault();
    given(clock.getZone()).willReturn(zone);
    given(clock.instant()).willReturn(now.atZone(zone).toInstant());
}
```

```java
@MockitoBean
Clock clock;

static final LocalDateTime NOW = LocalDateTime.of(2026, 11, 18, 20, 7);

@BeforeEach
void setUp() {
    fixClock(clock, NOW);
}
```

그 결과 검증이 이렇게 바뀌었다.

```java
// 전
assertThat(savedEvent.getLastFailedAt()).isNotNull();
// 후
assertThat(savedEvent.getLastFailedAt()).isEqualTo(NOW);
```

전에는 `run()` 안에서 시각을 얻어서, 재시도 대기 테스트는 시각을 인자로 받는 `processPendingEvents(evaluationTime)`을 직접 호출했다. 이제는 `run()`으로도 재현할 수 있다.

```java
@Test
void 스케줄러는_Clock의_현재_시각으로_재시도_대기를_판단한다() {
    OutboxEvent retryWaitingEvent = createRetryEvent(1L, 1, NOW.minusMinutes(9));
    outboxEventJpaRepository.save(retryWaitingEvent);

    sut.run();

    // 마지막 실패 후 9분 → 아직 대기
    assertThat(findEvent(retryWaitingEvent.getId()).getAttemptCount()).isEqualTo(1);
}
```

### 진행 순서

1. 테스트를 먼저 고정 시각 검증으로 바꾸고, 운영 코드를 바꾸기 전에 해당 테스트 10개가 실패하는지 확인했다. 이 시점에는 서비스가 아직 시스템 시계를 쓰고 있었다.
2. `ClockConfig`를 추가하고 두 클래스에 주입했다.
3. 전체 테스트 55개가 통과했다.

## 남은 점

- 이벤트 생성 시각(`createdAt`)은 아직 시스템 시계를 쓴다. 고정 시계 테스트에서는 생성 시각이 처리 시각보다 늦게 찍힐 수 있다. 지금은 둘을 비교하는 로직이 없어 문제가 없다.
- 주문·결제 쪽에도 `now()`가 남아 있다. 필요해지면 같은 방식으로 옮긴다.
