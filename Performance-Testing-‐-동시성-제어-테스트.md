### **1. 테스트 목표**

- 여러 참여자가 동시에 설문 응답을 제출할 경우 동시성 제어가 잘 되는지 확인한다.
- 락 기술마다 테스트 결과 성능을 확인하여 서비스 환경에 적합한 기술을 선정한다.

***

### **2.** 테스트 환경

- JMeter 5.6.3
- JDK 17
- Spring Boot 3.5.3
- MySql 8.0
- Redis Lettuce 3.5.3
- Redis Redisson 3.23.2

***

### 3. 테스트 대상

- Pessimistic Lock (비관적 락)
- Distributed Lock (Lettuce 분산 락)
- Distributed Lock (Redisson 분산 락)

***

### 4. Syncronized, 낙관적 락 제외한 이유

- 우리는 현재 분산 환경 구축을 고려하여 구조 고도화를 진행중이다.
- Syncronized와 낙관적 락은 자바 내부 서비스 로직 단계에서 락을 제어하는 방식이다.
- 우리는 분산 환경에서 유리한 기술을 우선적으로 테스트 대상으로 선별하였다.

***

### 5. 테스트 시나리오

- 우리는 신규 회원 유입을 목표로 선착순 100명의 참여자에게 각각 5000포인트씩을 지급하는 이벤트성 설문조사를 기획하였다.
- 하지만 해당 이벤트의 보상이 큰 만큼 많은 응답이 동시에 요청되어 동시성 문제가 발생할 것이 예상되었고, 실제로 테스트해보니 100건 보다 많은 요청이 처리된 것을 확인하였다.
- 그래서 여러 기술의 동시성 제어를 테스트하고 원하는 결과와 성능이 나오는지 확인한다.


<br>

- 테스트 조건
    - 유저 수 : 500
    - 요청 횟수 : 1
    - 총 요청 수 : 500
- 예상 테스트 결과
    - 요청 성공 수 : 100
    - 요청 실패 수 : 400
    - 에러율 : 80%

***

### 6. 테스트 결과 평가 기준

- 신빙성 있는 결과를 도출하기 위해 테스트는 5회씩 진행하여 평균 값을 근거로 한다.
- 결과에서 가장 중요하게 볼 것은 동시성 문제가 완벽하게 제어되는지 확인하는 것이고
- 그 다음으로 성능 결과와 확장성 등 요소들을 고려하여 결정한다.

***

### 7. 테스트 결과

- 비관적 락

![비관적1](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/1.png)<br>
![비관적2](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/2.png)<br>
![비관적3](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/3.png)<br>
![비관적4](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/4.png)<br>
![비관적5](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/5.png)<br>

<br>
- Lettuce

![Lettuce1](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/6.png)<br>
![Lettuce2](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/7.png)<br>
![Lettuce3](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/8.png)<br>
![Lettuce4](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/9.png)<br>
![Lettuce5](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/10.png)<br>

<br>
- Redisson

![Redisson1](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/11.png)<br>
![Redisson2](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/12.png)<br>
![Redisson3](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/13.png)<br>
![Redisson4](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/14.png)<br>
![Redisson5](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/performance-testing/%EB%8F%99%EC%8B%9C%EC%84%B1/15.png)<br>

<br>

- 결과 평균값 비교

|  | TPS | 에러율 |
|--| ---| -----|
|비관적락 | 48.6/sec | 80%|
|Lettuce | 36.02/sec | 80%|
|Redisson| 42.6/sec| 80%|

***

### 8. 결론

- 테스트 결과 세가지 테스트 모두 동시성 제어가 잘 된 것을 확인하였다.
- 요청 처리 성능은 Lettuce < Redisson < Redisson 이며 TPS가 약 6/sec 씩 차이가 난다.
- Lettuce는 성능으로나 구현복잡도로나 Redisson보다 떨어지므로 탈락했고
- 비관적 락과 Redisson 중에 성능은 떨어지지만 확장성까지 고려하여 Redisson을 선택하였다.


## [락 본문 바로가기](https://github.com/chill-jo/SURMILE/wiki/Decision-Log-%E2%80%90--Lock)
