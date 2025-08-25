### **1. 문제 상황**

- 주문 생성 시 포인트 차감 로직에서 다음과 같은 예외가 반복 발생.
- MYSQL이 **DeadLock**을 감지하면서 트랜잭션 롤백 처리

```
could not execute statement [Deadlock found when trying to get lock; try restarting transaction] 
update point set point_balance=?,updated_at=?,user_id=? where id=?


Caused by: com.mysql.cj.jdbc.exceptions.MySQLTransactionRollbackException: 
Deadlock found when trying to get lock; try restarting transaction
```

*** 

### **2. 원인 분석**

- MYSQL DeadLock 특징:
    - 기본 격리 수준인 REPEATABLE READ에서 쓰기 시 배타 락 발생. update 쿼리에서 DeadLock 확률이 높아짐.
        
        → 포인트를 수정할 때 포인트 히스토리도 동시에 저장하는 구조.
        
        → 포인트 수정, 히스토리 저장 두 가지의 쓰기 트랜잭션의 락을 점유하는 순서가 달라져 같은 row/리소스를 서로 기다리며 교착 상태가 발생한다. 
        
        → 교착 감지 시 자동으로 한 쪽 트랜잭션을 kill.

```
WARN 88797 --- [surveyApp] [io-8080-exec-57] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1213, SQLState: 40001
ERROR 88797 --- [surveyApp] [io-8080-exec-57] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
WARN 88797 --- [surveyApp] [io-8080-exec-81] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1213, SQLState: 40001
ERROR 88797 --- [surveyApp] [io-8080-exec-81] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
```

- Point update 쿼리와 PointHistory save 쿼리가 충돌
    - User 조회, Product 조회, Point 조회, Point 수정이 하나의 트랜잭션 안에서 처리 되어 전체 트랜잭션  시간이 길고, 락 점유 시간도 길어진다.
    - 이 과정에서 락 해제는 커밋 시점까지 지연되고 → DeadLock 확률 증가.

*** 

### 3. 해결과정

![db격리수준사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/1.png) <br>

<br>

- **격리수준:**
    - REPATABLE_READ에서 격리수준을 낮추면 Lost Update를 더 많이 만들어 내고,  높이게 된다면 DeadLock을 더 많이 발생할 수 있다고 생각했다. 그래서 단순 격리수준을 조정하는 것이 아니라, **트랜잭션의 분리, 락의 도입이** 조금 더 좋은 해결책이 될 수 있을 것 이라고 생각했다.

### 1차 개선

- DDD 기반 **도메인 분리**:
    - User, Product 트랜잭션과 Point **트랜잭션을 분리**.
- **트랜잭션 범위 최소화**:
    - 전체 트랜잭션의 시간을 줄여 락 점유 시간 감소.

**기존 구조**

: User ↔️ Point가 **직접 참조** 

→ User, Product 조회 + Point 수정이 같은 트랜잭션 안에서 묶여, DB에서 레코드 락이 걸리고 트랜잭션의 커밋 시점이 길어져 **데드락 가능성** 발생

<br>

![분리전성능사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/2.png) <br>

<br>

**도메인 분리 후**

: User, Product 조회 트랜잭션과 Point 수정 트랜잭션을 **독립적으로 처리** 

→ Point 쓰기 트랜잭션의 시간이 줄어들어 **데드락 발생 가능성 감소**

<br>

![분리후성능사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/3.png) <br>

도메인 분리로 에러율이 0%로 100% 감소

***

## -> 하지만 테스트 중 기대하는 DB와 실제 DB의 데이터 값이 달라짐

기대 값: 0

실제 DB값: 146

약 146원의 차이가 발생함

![146포인트사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/4.png) <br>

<br>

***

### **2차 개선**

### **1. 문제 상황**

- 주문 생성을 하는 제품의 가격은 1원이라, 요청이 200번이면 200원이 차감되어야 하는데, 실제 DB에는 54원만 차감 됨.

*** 

### 2. 원인 분석

- 트랜잭션 분리로 인한 **동시성 문제**
    - 기존에는 User, Product , Point, PointHistory가 같은 트랜잭션 안에 묶여 있어 DeadLock이 발생.
    - 도메인 분리 후 User, Product와 Point 수정을 별도 트랜잭션에서 수행.
    - DeadLock은 사라졌지만, 동시 수정 시 Lost Update 발생.
- **Lost Update** 현상
    - 두 개의 요청이 동시에 같은 Point row를 읽음.
    - 요청 A: balance = 200 읽음 → 1 차감 → balance = 199
    - 요청 B: balance = 200 읽음 → 1 차감 → balance =199
    - 두 개의 주문은 성공했지만 DB에는 199만 반영
    - 해당 과정이 반복되면서 200번의 요청 중 일부만 최종 반영 됨.

***

### 3. 해결과정

- 동시성의 문제로 인해 **락을 도입**하기로 결정.

1. **낙관적 락**
- **충돌 발생 시 예외만 발생**
    - @Version 필드가 있는 엔티티를 여러 트랜잭션이 동시에 수정하면 OptimisticLockException이 발생.
    - **예외를 잡아서 재시도하지 않으면** 일부 트랜잭션은 적용되지 않고 그냥 무시됨.
    - 즉, 성공한 요청만 반영되고 실패한 요청은 포인트 차감이 불가함.
- **비동기 + 이벤트 핸들러 구조 문제**
    - 이벤트가 비동기로 처리되면서 동시에 동일한 사용자 포인트를 수정됨.
    - 각 핸들러가 독립 트랜잭션에서 엔티티를 조회 → 수정 → flush → commit을 하므로, 낙관적 락 충돌이 발생할 수 있지만, **재시도 로직이 없으면 데이터 손실 발생**.
- **장점**
    - **데이터 정합성 보장**: 재시도를 통해 결국 모든 요청이 반영됨.
    - **비즈니스 보장**: 포인트 차감 같은 금전성 로직은 반드시 보장 필요.
- **단점**
    - **구현의 번거로움**:
        - @Retryable(Spring Retry), AOP, 혹은 직접 while-loop **재시도 코드 필요**.
        - 재시도 횟수, backoff 정책(딜레이, 지수 증가) 설계 필요.
    - **성능 부담**: 부하가 높을 경우 충돌이 많으면 재시도가 계속 발생 → 시스템 부하 가중.
    - **이벤트 기반 아키텍처와 충돌**: 비동기 핸들러에서 무한 재시도 시 장애 전파 가능 → DLQ(Dead Letter Queue) 같은 보조 메커니즘 필요.

1. **비관적 락**
- **충돌 자체를 차단**
    - @Lock(LockModeType.PESSIMISTIC_WRITE) 사용 시, JPA가 select ... for update 실행.
    - 하나의 트랜잭션이 row를 점유하면, 다른 트랜잭션은 해당 row를 수정하기 위해 **대기(block)** 상태가 됨.
    - 따라서 동시에 같은 row를 수정하는 충돌이 **애초에 발생하지 않음**.
- **비동기 + 이벤트 핸들러 구조에서의 장점**
    - 이벤트가 동시에 발생하더라도, 동일한 사용자 포인트 row는 순차적으로 처리됨.
    - 각 핸들러가 독립 트랜잭션으로 동작하더라도 DB 레벨에서 락을 잡아주기 때문에 **데이터 손실이 발생하지 않음**.
- **장점**
    - **데이터 정합성 보장**: 충돌을 방지하므로 재시도 로직 불필요. → 금전성 로직에 안전.
    - **구현 단순**: @Lock(PESSIMISTIC_WRITE) 또는 JPQL/Hibernate Hint만 추가해도 동작.
    - **예측 가능성**: 실패보다는 지연(대기)이 발생하므로 시스템 동작이 더 직관적.
- **단점**
    - **성능 저하 가능성**:
        - 동시에 많은 요청이 몰리면 대기 시간이 늘어나서 응답 지연.
        - DB connection pool을 잡아먹을 수 있음.
    - **데드락(Deadlock) 위험**:
        - 여러 row를 다른 순서로 점유하는 트랜잭션이 많을 경우, 데드락이 발생할 수 있음.
        - DB가 한쪽 트랜잭션을 kill 하므로 재시도 로직이 필요할 수도 있음.
    - **확장성 한계**:
        - 단일 DB 기반 락이므로, 트래픽이 폭증하거나 분산 환경(멀티 노드)에서는 한계가 있음.
        - 이 경우엔 Redisson 같은 **분산락** 고려 필요.

*** 

### 4. 결과

- 200개의 요청 → 실제 DB 정확히 200포인트 차감됨.
- 데이터 정합성 확보.
- 성능 저하가 발생.

<br>

![성능저하사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/5.png) <br>

![포인트0사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/6.png) <br>

<br>

***

### 5. 개선방향

- 확장성을 고려한 리펙토링이 계속 진행되어 가는 중에, DB에 부담을 줄 수 있는 환경은 무리가 있다고 생각했다.

<br>

![비관락다이어그램](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/7.png) <br>

<br>

- DB의 부하로 모든 메서드, 서비스의 영향을 줄 수 있기 때문에 Redis를 이용한 분산락으로 전환의 필요성을 느꼈다.
- 하지만, 분산락으로 전환 시 대규모 트래픽으로 인한 부하로 인한 레디스 서버 다운이나  다운으로 인해 생긴 추가적인 문제들을 고려하여 도입이 이뤄져야 한다고 생각했다.

<br>

![레디스다이어그램](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/2/8.png) <br>

<br>

***

### 6. 회고

- 낙관적 락은 성능적으로 유리했으나, **재시도 로직이 빠진 구조에서는 데이터 손실**이 불가피했다.
- 비관적 락은 성능은 떨어졌지만, 금전성 도메인(포인트 차감)에서는 **정합성이 최우선**이므로 더 적합한 전략이였다.
- "**정합성을 위해 성능을 양보**"하는 선택을 하게 됐다. 하지만, DB의 부하를 주는 선택과 동시에 처음에 해결하려던 데드락의 위험성을 다시 만든 방법이였다고 생각을 하게 됐다.
- 추후 확장 시에는 **분산락(Redis, Zookeeper 등)** 혹은 **CQRS/이벤트 소싱**으로 더 높은 확장성과 성능을 보장하는 구조를 고민할 수 있다고 생각했다.
