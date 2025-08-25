### **1. 문제 상황**

- **주문(Order)** 과 **설문(Survey)** 은 도메인 이벤트 발행 시점에 **자신의 트랜잭션만 성공하면 완료**로 처리됨.
- 포인트 차감(금전성 로직)은 별도의 비동기 이벤트 핸들러에서 처리되므로, **포인트 부족 / 차감 실패와 무관하게 주문·설문은 생성 완료 상태**가 됨.
- 결과적으로 사용자의 포인트가 부족하더라도 주문과 설문은 완료 상태로 남아, **데이터 정합성 붕괴** 발생.

***

### **2. 원인 분석**

- **트랜잭션 경계 불일치**
- 주문/설문 생성 트랜잭션 ↔ 포인트 차감 트랜잭션이 분리.
- 서로 다른 트랜잭션에서 실행되므로 **원자성(Atomicity)** 이 깨짐.
- **비동기 이벤트 처리의 한계**
    - 이벤트 발행 후 핸들러가 실패해도, 발행 측 트랜잭션은 이미 커밋됨.
    - 이로 인해 주문/설문은 "성공"인데, 포인트 차감은 "실패
- **금전성 로직의 특수성**
    - 포인트는 "반드시 성공/실패가 함께 보장"되어야 하는 핵심 도메인.
    - 단순 비동기 처리만으로는 이러한 **일관성**을 보장할 수 없음.

***

### 3. 해결과정

### 1차 개선

- **Saga 패턴 도입 (Choreography 기반)**

<br>

![주문생성사가패턴사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/1.png) <br>

<br>

- 주문/설문 → **포인트 차감 이벤트 발행**
- 포인트 차감 성공 → 주문/설문 상태 CONFIRMED 로 변경
- 포인트 차감 실패 → 주문/설문 상태 CANCELED 로 보상 트랜잭션 처리
- **상태 전이(ENUM 상태 값) 도입**
    - 기존: 201 CREATED (완료)
        
        변경: 202 ACCEPTED → PENDING_PAYMENT(결제 준비) → *CONFIRMED*(결제 완료) → CANCELED(결제 취소)
        
    - 즉, **최종 상태는 포인트 도메인 결과에 따라 결정**되도록 설계
- **트랜잭션 보상 처리**
    - 만약 포인트 차감 실패 → 주문/설문은 "취소" 상태로 업데이트
    - 부분적으로 커밋된 트랜잭션을 보상 트랜잭션으로 무효화

<br>

![이벤트발행실패시사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/2.png) <br>

<br>

- **발생한 문제:**
    - 주문 생성 완료 후 이벤트 발행 → 포인트 메서드 로직 실패  or 로직 후 **이벤트 발행 실패**
    - 포인트 메서드의 문제로 정상 종료 or 보상 트랜잭션이 이뤄지지않아 상태 전이 없이 “결제 준비”상태로 남게  됐다.
- 위 경험을 통하여, 이벤트 자체를 유실 없이 안전하게 DB에 남겨둬야 한다는 필요성을 느끼게 됐고 Outbox패턴을 도입해야겠다고 생각했습니다.

***

### 2차 개선

- **Outbox의 도입**

![아웃박스오더생성사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/3.png) <br>

<br>

![아웃박스오더흐름](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/4.png) <br>

<br>

```
public class OrderOutboxScheduler {

    private final ObjectMapper objectMapper;
    private final OrderOutboxRepository orderOutboxRepository;
    private final ApplicationEventPublisher eventPublisher;

    private static final int MAX_RETRY = 5;

    @Scheduled(fixedDelay = 10_000)
    @Transactional
    public void publishOutboxEvents() throws Exception {
         List<OrderOutbox> unpublished = orderOutboxRepository.findByStatusAndPublished(OrderOutBoxEnum.READY, false);
```

***

### 4.결과

![포스트맨결제준비](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/5.png) <br>

<br>

![포스트맨결제취소](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/6.png) <br>

<br>

![결제취소db사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/1/7.png) <br>

<br>

- 생성 시 완료가 아닌 결제 준비, 성공 시 결제 완료, 포인트 부족 시 결제 취소의 상태 값을 만들어 DB에 저장 , POINT DB와 정합성을 만들었다.
- 주문/설문은 이제 생성 직후 "완료"가 아님 → 반드시 포인트 차감 결과에 따라 최종 상태가 정해짐.
- 포인트 부족 시 자동으로  전체 롤백이 아닌 CANCELLED(결제 취소) 상태로 보상 트랜잭션이 발행하도록 설계했다.
- 금전 로직과 비즈니스 로직이 분리되면서 최종적으로 일관성을 유지하였다.
- 외부 사용자는 주문/설문을 생성했더라도 "포인트 결제 실패 → 취소" 로 직관적으로 확인 가능.
- 재시도 5회, 10초 주기로 조회를 하는 것은 실제 운영환경에서 겪어보지 못해, 너무 빠른 주기 또는 많은 회수로 재시도를 하게 된다면 부하가 될 것이라 판단했다.  실제 운영환경이라면 모니터링을 통해 파악을 해야한다고 생각했다.

### 장점:

- **안정성:**  saga패턴으로 인해 이벤트 유실이 발생하는 것을 알게 돼, DB에 저장하여 이벤트 유실을 막을 수 있게 됐습니다.
- **재시도**: findByStatusAndPublished 해당 메서드로 재시도를 통한 재 발행이 가능하게 됐습니다.
- **확장성**: 추후 외부 기술 도입(RabbitMQ,Kafka)을 도입하여 확장이 가능하다고 생각하였습니다.

### 단점:

- Polling: 주기적으로 계속 발행이 안된 이벤트를 조회하게 된다. 규모가 점점 커지면서 DB에 부하가 커질 것 이라 생각했다.
- ApplicationEventPublisher을 사용하여 이벤트를 처리하다보니, 대규모 이벤트 처리 시 부하가 생길 것 이라 생각했다.
- ApplicationEventPublisher의 이유로 서버가 다운된다면,  이벤트가 유실될 위험성이 있다고 판단했다.

***

### 개선 방향

- 애플리케이션 메모리에서만 발행하면 서버가 다운되면 정보들이 날아간다는 것을 알게 돼 외부기술 도입의 필요성을 더욱 느끼게 됐다.
- 현재 구조에서는 이벤트 처리량이 많아질 경우 스레드 고갈 및 DB Polling으로 인한 병목 현상이 발생할 수 있으며, 비동기 실행으로 인한 처 순서 문제, 재시도 로직 관리, 누락 이벤트 처리, 이벤트 중복 처리 등의 문제가 남아있다. 또한 스케줄러 기반 구조 특성 상 지연이 발생한다.
- 추후 MSA 도입 시에는 외부 메시지 큐(RabbitMQ, Kafka )를 도입하는 것이 필요하다. 내부 트래픽 부하의 문제와 트래픽 폭주 및 대규모 트래픽에서도 안정적인 응답성을 만들어내야 할 것 같다고 생각했다. 또 누락된 이벤트를 추적할 수 있으며, 실시간 이벤트 발행으로 빠른 응답이 가능해진다.
- 정합성을 높이기 위해서 무엇을 해야하는가? ACID을 충분히 이해하고 고민해봐야한다고 생각했습니다.

***

### 5. 회고

- **비동기 이벤트 아키텍처의 유실성**
    - 단순 이벤트 발행만으로는 정합성을 보장할 수 없다는 것을 알게 됐습니다.
    - 비동기 이벤트로 처리하면 이벤트 데이터의 손실, 좀비 데이터, 상태 불일치 같은 문제들이 생긴다는 것을 알았고, 이벤트를 관리하는 outbox가 필요한 이유를 깨닫게 됐습니다.
- **Saga 패턴**
    - saga 패턴을 학습하면서, 분산 트랜잭션 문제를 단순히 DB차원에서 해결하는 것이 아닌, 이벤트 흐름과 보상 트랜잭션을 통해 유연하게 관리 할 수 있다는 점을 알게 됐습니다.
    - 하지만, 과정에서 보상 트랜잭션을 놓치지 않게 관리해야 하며, 각 도메인 상태 전이를 일관성 있게 관리해야 하는 복잡성이 만들어 진다는 것을 알게 되었습니다.
    - 실제로 구현하면서 트랜잭션의 경계를 알게 되는 시간이였다고 생각합니다.


