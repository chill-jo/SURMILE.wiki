### **1. 테스트 목표**

- 여러 참여자가 설문 응답을 위해 설문 조회를 요청할 경우 응답 속도를 확인한다.
- 캐시 적용 전과 후의 응답 속도를 확인하고 성능 차이를 비교한다.

***

### **2.** 테스트 환경

- JMeter 5.6.3
- JDK 17
- Spring Boot 3.5.3
- MySql 8.0
- Redis Lettuce 3.5.3
- Spring Cache

***

### 3. 테스트 대상

- 캐시 적용 전
- Spring Cache + Redis Lettuce

***

### 4. 테스트 시나리오

- 우리는 신규 회원 유입을 목표로 선착순 100명의 참여자에게 각각 5000포인트씩을 지급하는 이벤트성 설문조사를 기획하였다.
- 하지만 해당 이벤트의 보상이 큰 만큼 많은 응답이 동시에 요청되어 트래픽 과부하가 예상되었고, 실제로 테스트해보니 일부 요청이 서버의 자원 고갈로 연결 실패 에러가 발생하는 것을 확인하였다.
- 그래서 캐시를 테스트하고 원하는 결과와 성능이 나오는지 확인한다.
- 테스트는 미리 찾아놓은 에러가 발생하지 않는 최대 조건으로 설정하여 테스트한다.
(오류가 발생하지 않는 최대 성능 지점)

- 테스트 조건

| |유저 수 | 요청 횟수| 총 요청 수|
|-|---- |----| ----|
|캐시 적용 전| 2000 | 10| 20000|
|캐시 적용 후| 3000 | 10 | 30000| 

- 예상 테스트 결과
    - 요청 성공 수 : 전부
    - 요청 실패 수 : 0
    - 에러율 : 0%

***

### 6. 테스트 결과 평가 기준

- 각 테스트의 에러율 0%의 최대성능을 기준으로 성능을 측정한다.
- 결과에서 가장 중요하게 볼 것은 에러율과 응답시간시간, TPS이며
- TPS를 비교하여 성능 차이를 산출한다.

***

### 7. 테스트 결과

- 캐싱 전

![캐싱 전 표사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/1.png)<br>
![캐싱 전그래](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/2.png)<br>

<br>

- 캐싱 후

![캐싱 후 표사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/3.png)<br>
![캐싱 후 그래프](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/4.png)<br>

<br>

- 결과 데이터 비교

|  | 에러율 | 처리 소요시간 | TPS | 결과 |
|--| ----| -----| ----| ----|
|캐싱 전 | 0% | 14s | 1520.8/sec | 캐싱 후의 0.31배 속도 |
|캐싱 후 | 0% | 6s | 4897.2/sec | 캐싱 전의 3.22배 속도 |

***

### 8. 결론

- 캐시를 적용 한 후가 전보다 3배 이상의 성능 효율을 보여주었다.
- 이 말은 기존보다 세 배 이상의 요청을 에러없이 처리할 수 있다는 말이며,
- 그만큼 DB에 가해지는 부담이 줄어들어 훨씬 안정적인 운영이 가능하다는 의미이다.
- 우리는 캐시를 적용하여 서버 자원관리를 더욱 안정적으로 하기로 하였으며, 추가로 성능향상에 도움이 되는 방법들을 모색해 나갈 것이다.


## [캐시 본문 바로가기](https://github.com/chill-jo/SURMILE/wiki/Decision-Log-%E2%80%90-Cache)