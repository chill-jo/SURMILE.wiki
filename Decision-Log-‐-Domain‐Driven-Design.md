## 도입 배경

- **도메인 간 직접 참조로 인한 결합도 증가  → 변경 전파, 순환 참조 위험**
    - 강한 결합으로 인해 변경 전파 범위가 넓어져, 한 도메인의 수정이 다른 도메인에 쉽게 영향을 미쳤다.
    - 도메인이 독립적으로 진화하기 어렵고, 유지보수성이 저하된다.
    - 특히 양방향 연관을 허용하면 **순환 참조** 위험까지 발생한다. 이는 빌드/배포 단계에서도 복잡성을 가중시킨다.

![기존연관관계사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/3/1.png) <br> <br>

- **트랜잭션 경계 설정의 복잡성 → 데이터 정합성 보장할 수 없음**
    - 여러 엔티티가 직접 결합된 상태에서 한 트랜잭션에 묶이게 되면, 트랜잭션 경계가 모호해졌다.
    - 그 결과 동시성 제어(락 경합) 문제가 발생하고, 데이터 정합성 보장이 어려워진다.
    - 특히 한 트랜잭션 안에서 여러 애그리거트를 동시에 수정하려고 하면, **애그리거트 내부 규칙이 깨질** 위험이 있었다.
- **비즈니스 규칙 흩어짐 → 유지보수성 떨어짐**
    - 규칙이 도메인 엔티티, 응용 서비스까지 흩어져 있어, 한 규칙을 이해하거나 변경하기 위해 여러 계층을 추적해야 했다.
    - 이로 인해 코드 가독성과 유지보수성이 크게 떨어졌다.
    - 새로운 요구사항이 추가될 때 변경 범위가 넓어져, 개방-폐쇄 원칙(OCP)을 지키기 어려워졌다.
    - 도메인 엔티티가 단순 데이터 홀더 역할로 머물면서, 단일 책임 원칙(SRP)이 약화되었다.
- **확장성의 한계**
    - 강한 결합 구조 때문에 특정 기능을 다른 서비스로 분리하거나 확장하려 할 때, 전체적인 구조 변경이 필요했다.
    - 결과적으로 마이크로서비스 아키텍처로 전환하거나, 일부 기능만 독립 배포가 어렵다.
    - 새로운 도메인 요구사항을 수용할 때마다 기존 도메인을 수정해야 해서, 시스템의 확장 가능성이 제한되었다.

***

## 의사결정 과정

- **결합도**를 낮추기 위해 → **간접 참조, Facade 패턴 도입**
- **트랜잭션 경계**를 명확히 하기 위해 → **Bounded Context 설정**, **도메인 이벤트, SAGA 패턴 적용**
- **도메인 응집도를 높이**기 위해 → **애그리거트 설정**, **도메인에 행동과 정책을 집중**
- 시스템 **확장성**을 확보하기 위해 → **인프라 계층을 활용한 분리**

***

## 애그리거트 분석 
![애그리거트사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/3/2.png) <br> <br>

### 애그리거트 분석 및 설계

- **데이터 생명주기가 동일한 도메인 객체들을 하나의 애그리거트로 묶음**
    - 애그리거트 루트를 명확히 설정하고, 루트를 통해 하위 엔티티에 접근하도록 수정
- **Value Object(VO) 적용 기준 정립**
    - **필드를 하나로 묶을 수 있는 경우**: `SurveyInfo`, `OrderItem`
    - **식별자가 불필요한 경우**
    - **도메인 의미를 드러내는 타입으로 설정**해 비즈니스 규칙을 명확히 표현: `SurveyPoint`, `OrderItemPoint`, `ProductPoint`
        - 설문에 책정된 가격, 상품 가격은 Point 단위로 사용됨.
        - 단순 숫자 타입인 Long 보다 직관적이다.
        

## 간접참조

- 직접적인 엔티티 참조를 피하고 필요한 경우 식별자(ID)를 통해 연관성을 유지함으로써, 각 애그리거트의 독립성을 보장하고 변경 영향 범위를 제한하였다.
- 이러한 설계 변경으로 ERD 상의 연관관계 수가 확연히 줄어들어 도메인 모델 구조가 단순화되고, 복잡한 트랜잭션 관리와 데이터 정합성 유지가 용이해졌다.
- Survey 애그리거트 내에서는 Survey가 Question과 Option을 포함하는 관계를 **간접 참조** 방식의 `@OneToMany` 연관관계로 설계하였다.
    - 이를 통해 애그리거트 루트(Survey)를 통해서만 하위 엔티티(Question, Option)에 접근하도록 제한함으로써, 애그리거트 경계를 명확히 하고 도메인 모델의 응집도를 유지하였다.<br><br>

![mvp erd사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/3/3.png) <br>
기존 ERD  <br> <br>
![v2 erd사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/3/4.png) <br>
간접참조 적용 후 ERD  <br>

## 파사드 패턴

- 다른 도메인에서 특정 도메인의 내부 구현이나 세부 로직에 직접 의존하지 않고 안전하게 기능을 활용하기 위해 추상화 되어 있는 **파사드(Facade)**를 적용하였다.
- 이를 통해 도메인 간 결합도를 낮추고, 외부 도메인에서 필요한 기능을 인터페이스를 통해 제공함으로써 내부 복잡성을 캡슐화하였다.
- 결과적으로 한 도메인의 변경이 다른 도메인에 미치는 영향을 최소화할 수 있었다.

```
public interface SurveyAnswerFacade {
    void validateParticipated(Long userId, Long surveyId);
    Long getParticipatedCount(Long surveyId);
}
```

<br>

```
public class SurveyAnswerQueryService implements SurveyAnswerFacade {

    private final SurveyAnswerRepository surveyAnswerRepository;

    public void validateParticipated(Long userId, Long surveyId){
        if(surveyAnswerRepository.existsBySurveyIdAndUserId(surveyId, userId)){
            throw new AnswerException(AnswerErrorCode.SURVEY_ALREADY_PARTICIPATED);
        }
    }

    @Override
    public Long getParticipatedCount(Long surveyId) {
        return surveyAnswerRepository.countBySurveyId(surveyId);
    }
}
```

## 이벤트 발행과 SAGA 패턴, 아웃박스 패턴의 적용

- 도메인 간 트랜잭션 범위를 명확히 분리하기 위해, **비동기 이벤트 기반**으로 도메인 간 통신을 설계했다.
- 발행 측과 수신 측 트랜잭션이 독립적으로 처리되면서, 수신 측 로직이 실패하더라도 발행 측 트랜잭션은 이미 성공 처리되는 일관성 문제가 발생했다.
    
    ### → **SAGA 패턴 적용**

![사가패턴사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/3/5.png) <br> <br>

- 발행 도메인은 초기 요청 처리 시 대기 상태(`pending`)로 상태를 설정하고, 수신 도메인은 이벤트 수신 후 비즈니스 로직을 실행하며 성공 또는 실패 결과에 따라 이벤트를 다시 발행한다.
- 발행 도메인은 수신 결과 이벤트를 받아 상태를 갱신함으로써, 수신 측 로직 실패 시에도 발행 측의 상태를 변경할 수 있도록 보장한다.
    - 주문 생성 시 포인트 도메인의 EventHandler
        
        ```
        public class OrderPointEventHandler {
        
            private final PointEarnRedeemService pointEarnRedeemService;
            private final ApplicationEventPublisher eventPublisher;
        
            @Async
            @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
            public void handleOrderCreateEvent(OrderCreateEvent event) {
                try {
                    pointEarnRedeemService.decreasePoint(
                            event.getUserId(),
                            PointBalance.of(event.getTotalAmount()),
                            event.getOrderId());
                }
                catch (PointException e) {
                    eventPublisher.publishEvent(new PointRedeemFailedEvent(event.getOrderId(),
                            event.getUserId()));
                    log.info("포인트 차감 실패(PointException) – orderId={}, userId={}, reason={}",
                            event.getOrderId(), event.getUserId(), e.getMessage(), e);
                            log.info("포인트 차감 메서드 금액 실패 후 이밴트 발행");
        
                }
                catch (Exception e){
                    eventPublisher.publishEvent(new PointRedeemFailedEvent(event.getOrderId(),
                            event.getUserId()));
                    log.info("포인트 차감 실패(기타) – orderId={}, userId={}", event.getOrderId(), event.getUserId(), e);
        
                    log.info("포인트 차감 메서드 실패 후 이밴트 발행");
                }
            }
        }
        ```
        
    - 포인트 차감 후 주문 도메인의 EventHandler
        
        ```java
        public class OrderCreatedEventHandler {
        
            private final OrderRepository orderRepository;
        
            /**
             * 이벤트 발행 수신 성공시 결제 상태 확정 이벤트
             * @param event  -> 포인트 차감 성공 이벤트 로직
             */
            @Async
            @Transactional(propagation = Propagation.REQUIRES_NEW)
            @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
            public void PointSucceedEvent(PointRedeemSucceededEvent event) {
                log.info("이벤트 성공 컨펌으로 변경 메서드");
                Order order = orderRepository.findByIdAndIsDeletedFalse(event.getOrderId())
                        .orElseThrow(() -> new OrderException(OrderErrorCode.NOT_FOUND_ORDER));
                order.confirm();
                    }
            /**
             * 이벤트 발행 수신 실패 시 결제 상태 확정 이벤트
             * @param event
             */
            @Async
            @EventListener
            @Transactional(propagation = Propagation.REQUIRES_NEW)
            public void PointFailedEvent(PointRedeemFailedEvent event) {
                log.info("이벤트 실패 캔슬로 변경 메서드");
        
                Order order = orderRepository.findByIdAndIsDeletedFalse(event.getOrderId())
                        .orElseThrow(() -> new OrderException(OrderErrorCode.NOT_FOUND_ORDER));
        
                order.cancel();
            }
        }
        
        ```
        
- SAGA 패턴을 적용했으나, 이벤트 발행 과정에서 네트워크 장애 등으로 인해 발행 자체가 실패할 경우를 대비한 **재시도 로직이 부재**했다. 이로 인해 이벤트 발행 실패 시 복구 불가능한 상태에 빠질 위험이 존재했다.
    
    ### → **Outbox 패턴 적용**
    
- 이를 해결하기 위해 **아웃박스 패턴(Outbox Pattern)** 을 도입하였다. 발행 도메인은 이벤트 발생 시 `Outbox` 엔티티를 생성하며, 이벤트 객체를 직렬화한 `payload`와 함께 상태를 `READY`로 저장한다. 이후 스프링 스케줄러가 주기적으로(10초마다) `READY` 상태의 이벤트를 조회하여 재발행을 수행한다.
- 재발행은 최대 5회까지 시도하며, 모든 재시도가 실패할 경우 해당 이벤트의 상태를 `FAILED`로 변경하여 무한 재시도로 인한 리소스 낭비를 방지한다. 이렇게 함으로써 **이벤트 발행의 실패 복원력**을 보장할 수 있게 되었다.
- 주문 생성 시 포인트 도메인의 EventHandler → 로직 실행 결과 아웃박스 이벤트 저장
    
```
    @Async
        @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
        public void handleOrderCreateEvent(OrderCreateEvent event) {
            try {
                pointEarnRedeemService.decreasePoint(
                        event.getUserId(),
                        PointBalance.of(event.getTotalAmount()),
                        event.getOrderId());
            }
            catch (PointException e) {
                PointRedeemFailedEvent pointFailedEvent = new PointRedeemFailedEvent(event.getOrderId(), event.getUserId());
                publishOutbox(pointFailedEvent);
            }
            catch (Exception e){
                PointRedeemFailedEvent pointFailedEvent = new PointRedeemFailedEvent(event.getOrderId(), event.getUserId());
                publishOutbox(pointFailedEvent);
            }
        }
    
        private void publishOutbox(PointRedeemFailedEvent event){
            PointOutbox pointOutbox = PointOutbox.of(
                    "Order-Fail",
                    event.getTargetId(),
                    toJson(event)
            );
            pointOutboxRepository.save(pointOutbox);
        }
    
        private String toJson(Object event){
            try{
                return objectMapper.writeValueAsString(event);
            }catch(JsonProcessingException e){
                throw new PointException(PointErrorCode.CANNOT_CONVERT_PAYLOAD);
            }
        }
 ```
    

## 의존성 역전
- 의존성 역전(Dependency Inversion) 원칙을 도입하여 도메인 계층이 구체적 구현체가 아닌 **Repository 인터페이스에만 의존**하도록 설계했다.
- 실제 데이터 접근은 구현체(`RepositoryImpl`)에서 담당하도록 구조화하였다.
- 도메인과 인프라 계층 간 결합도를 낮추어 테스트 용이성과 모듈 교체성을 확보할 수 있다.
- 인터페이스를 통한 추상화로 도메인의 핵심 비즈니스 로직이 인프라 변경에 영향을 받지 않도록 보장한다.
```
@Repository
@RequiredArgsConstructor
public class ProductRepositoryImpl implements ProductRepository {

    private final ProductJpaRepository productJpaRepository;

    @Override
    public Page<Product> findAllByStatusAndIsDeletedFalse(Status status, Pageable pageable) {
        return productJpaRepository.findAllByStatusAndIsDeletedFalse(status,pageable);
    }

    @Override
    public Optional<Product> findByIdAndStatusAndIsDeletedFalse(Long id, Status status) {
        return productJpaRepository.findByIdAndStatusAndIsDeletedFalse(id,status);
    }
```

## 도메인 캡슐화

- 도메인 캡슐화를 적용하여 **도메인이 데이터와 행동을 모두 포함**하도록 설계하고, 비즈니스 규칙과 의사결정 로직을 도메인 모델에 집중시켰다.
- 이를 통해 도메인 **외부에서 내부 상태를 직접 수정하지 못하도록** 보호할 수 있다.
- 응용 계층이나 인프라 계층에 로직이 분산되는 것을 방지해 변경에 대한 영향 범위를 최소화할 수 있었다.

## 배운점

> - **비즈니스 규칙을 도메인에 응집함으로써 규칙 변경 시 로직에 미치는 영향을 최소화하여 개발과 유지보수가 용이해졌으며, 비록 MSA로 전환하지 않은 상태에서도 DDD를 적용한 도메인 중심 설계의 장점을 개발 단계부터 경험할 수 있었다.**
> - **트랜잭션과 일관성을 비동기 이벤트 기반으로 관리하면 복잡한 연관도 안전하게 처리할 수 있지만, 이벤트 실패와 롤백 등 후 처리 방법을 고려해야 한다.**
> - **도메인이 특정 기술에 종속되지 않고, 인터페이스를 통해 인프라 계층과 의존성을 역전시킴으로써 외부 기술 변경 시 영향이 최소화 될 수 있다.**


