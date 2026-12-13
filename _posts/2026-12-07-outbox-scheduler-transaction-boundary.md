---
title: "Spring 스케줄러, 어디에 @Transactional을 붙일까?"
description: "스케줄러에서 작업 목록을 한 번에 조회하고, 각 작업을 독립적으로 커밋하는 방법을 정리합니다."
categories: ["[개인 프로젝트] OMS + WMS", "2. 심화 노트"]
tags: [outbox, spring, transaction]
---

## 작업은 한꺼번에 읽는데, 커밋은 한 건씩 할 수 있을까?

스케줄러에서 처리 대상 목록을 조회하고 이후 개별 건들을 하나씩 처리한다면, 처리 대상을 조회할 때부터 트랜잭션을 걸어야 할까?

이 고민은 결제시 출고를 생성해주는 이벤트를 처리하는 아웃박스를 구현하면서 생겼다. [OMS·WMS 프로젝트 소개]({% post_url 2026-11-10-oms-wms-lab-introduction %})

출고 생성 이벤트 목록을 조회해서 하나씩 처리하는 스케줄러를 개발하던 중이었다. 대기 상태 이벤트들을 Spring 스케줄러가 한 번에 조회하고 순서대로 처리한다. 이때 뒤의 작업이 실패해도 앞에서 끝낸 작업은 DB에 남기고 싶었다.

```java
public class ShipmentScheduler {

    // @Transactional <-- ??
    @Scheduled(fixedRate = 10000)
    public void run() {

        List<OutboxEvent> shipmentCreationEvents = outboxEventJpaRepository.findByEventTypeAndStatus(
            "SHIPMENT_CREATION_REQUESTED", OutboxEventStatus.PENDING);

        for (OutboxEvent event : shipmentCreationEvents) {
            shipmentService.createShipmentFromEvent(event.getId(), LocalDateTime.now());
        }
    }
}

public class ShipmentService {

    @Transactional
    public void createShipmentFromEvent(Long eventId, LocalDateTime now) {

        OutboxEvent event = outboxEventJpaRepository.findById(eventId).orElseThrow();

        // 출고를 생성하고 이벤트에 완료 상태를 기록한다.
    }
}
```

## 방법 1. 한 건씩 커밋하려면 처리 메서드에 `@Transactional`

스케줄러는 처리 후보를 조회한 뒤 각 이벤트의 ID를 **개별 처리** 서비스에 넘긴다. 서비스는 트랜잭션 안에서 ID로 이벤트를 다시 조회한다. 스케줄러에 바깥 트랜잭션이 없으므로, 기본 전파 방식인 `REQUIRED`가 서비스 호출마다 새 트랜잭션을 시작한다.

```java
// ShipmentScheduler
@Scheduled(fixedRate = 10000)
public void run() {
    // 후보를 조회하고 건별로 서비스를 호출한다.
}

// ShipmentService
@Transactional
public void createShipmentFromEvent(Long eventId, LocalDateTime now) {
    // 출고를 생성하고 이벤트에 완료 상태를 기록한다.
}
```

## 방법 2. 스케줄러에도 트랜잭션을 걸고 `REQUIRES_NEW`를 쓰면?

스케줄러에서 처리 후보를 조회할 때부터 트랜잭션을 시작할 수 있다. 개별 처리 서비스에는 `REQUIRES_NEW`를 사용하여 바깥 트랜잭션을 잠시 중단하고 새 트랜잭션을 시작하게 한다.

하지만 이 방식은 아래 단점이 있다.

- 바깥 트랜잭션이 이미 DB 커넥션을 확보했다면, 그 커넥션을 유지한 채 개별 작업에 별도 커넥션을 사용한다.
- Long Transaction: 전체 for문이 종료될 때까지 외부 트랜잭션이 유지된다.
- Lock 문제 (여기서는 해당 사항 없음): 외부 트랜잭션이 획득한 Lock으로 인해 내부 트랜잭션이 대기할 수 있음.

```java
// ShipmentScheduler
@Transactional
@Scheduled(fixedRate = 10000)
public void run() {
    // ...
}

// ShipmentService
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void createShipmentFromEvent(Long eventId, LocalDateTime now) {
    // ...
}
```

## 내 프로젝트에 적용한 방식

이번 프로젝트에서는 방법 1을 선택했다. 스케줄러는 처리할 이벤트를 찾고 ID를 넘기는 역할만 맡아서, 목록 조회부터 전체 반복문을 트랜잭션으로 묶을 이유가 없었다.

출고 서비스는 ID로 이벤트를 다시 조회하고, 출고 생성과 이벤트 완료 표시를 한 트랜잭션으로 묶었다. 이렇게 이벤트 한 건을 커밋 단위로 잡아 뒤의 이벤트에서 롤백이 발생해도 앞에서 커밋한 출고와 완료 기록은 DB에 남기도록 했다.

## 구현할 때 주의할 점

Spring의 **기본 프록시 방식**에서는 같은 클래스의 메서드를 직접 호출하면 호출 대상에 붙인 `@Transactional`이 적용되지 않는다. 스케줄러에서 별도 Spring 빈의 처리 메서드를 호출하도록 구성해야 한다.

```java
// 두 메서드가 같은 Spring 빈에 있는 경우 주의!!

@Scheduled(fixedRate = 10_000)
public void run() {
    // 후보 목록을 조회한 다음
    for (OutboxEvent event : pendingEvents) {
        processEvent(event.getId()); // 직접 호출이므로 아래 애너테이션이 적용되지 않는다.
    }
}

@Transactional
public void processEvent(Long eventId) {
    // 이벤트 한 건을 처리한다.
}
```
