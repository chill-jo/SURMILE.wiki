### **1. 테스트 목표**

- 여러 참여자가 설문 응답을 위해 설문 조회를 요청할 경우 응답 속도를 확인한다.
- 캐시 적용 전과 후의 응답 속도를 확인하고 성능 차이를 비교한다.

***

### **2.** 테스트 환경

- K6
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

이벤트로 인해 트래픽이 순간적으로 급증할 수 있기에 성능 테스트 진행
- 스파이크 테스트
- 부하 테스트
- 내구성 테스트
1. 스파이크 테스트로 순간적으로 처리 가능한 최대 트래픽 수 확인
2. 부하 테스트로 지속 처리 가능한 트래픽 수 확인
3. 내구성 테스트로 서버 내구성 확인

***

### 5. 테스트 평가 기준

- 각 테스트 별 캐시 적용 전과 후의 처리량, 소요 시간, TPS를 측정한다. 
- TPS를 비교하여 성능 차이를 산출한다.

***

### 6. 테스트 결과

#### 스파이크 테스트

| | 최대 유저 수 | 요청 횟수 |
|-|---- | ---- |
|캐시 적용 전| 1200 | 1 |
|캐시 적용 후| 1900 | 1 |

(최대 유저 수 초과 시 자원 고갈로 time out 연결 해제)

- 캐시 적용 전<br>
![캐싱 전 스파이크 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/NoCache_1200_spike.png)<br>
- 캐시 적용 후<br>
![캐싱 후 스파이크 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/Cache_1900_spike.png)

- 결과 데이터 비교

|  | 처리량 | 처리 소요시간 | TPS |
|--| ----| -----| ----|
|캐시 적용 전| 1200 | 4.5s | 266/sec |
|캐시 적용 후| 1899 | 3.8s | 497/sec |

***
#### 부하 테스트

| | 유저 수 ramp up |
|-|---- |
|캐시 적용 전| 1 ~ 900 |
|캐시 적용 후| 1 ~ 900 |

(900 초과 시 자원 고갈로 time out 연결 해제)

- 캐시 적용 전<br>
![캐싱 전 부하 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/NoCache_1-900_rampup.png)<br>
- 캐시 적용 후<br>
![캐싱 후 부하 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/Cache_1-900_rampup.png)

***
- 결과 데이터 비교

|  | 처리량| 처리 소요시간 | TPS |
|--| ----| -----| ----|
|캐시 적용 전| 9260 | 30s | 307/sec |
|캐시 적용 후| 28688 | 30s | 952/sec |

#### 내구성 테스트

|  | 유저 수 | 요청 시간 |
|--|---- | ----|
|캐시 적용 전| 900 | 5m |
|캐시 적용 후| 900 | 5m |

- 캐시 적용 전<br>
![캐싱 전 내구성 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/NoCache_900_5m.png)<br>
- 캐시 적용 후<br>
![캐싱 후 내구성 테스트](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/performance-testing/%EC%BA%90%EC%8B%9C/Cache_900_5m.png)

- 결과 데이터 비교

|  | 처리량 | 처리 소요시간 | TPS |
|--| ----| -----| ----|
|캐시 적용 전 | 119634 | 5m | 395/sec |
|캐시 적용 후 | 377301 | 5m | 1252/sec |

***

### 7. 결론

- 캐시를 적용 한 후가 전보다 3배 이상의 성능 효율을 보여주었다.
- 이 말은 기존보다 세 배 이상의 요청을 에러없이 처리할 수 있다는 말이며,
- 그만큼 DB에 가해지는 부담이 줄어들어 훨씬 안정적인 운영이 가능하다는 의미이다.
- 우리는 캐시를 적용하여 서버 자원관리를 더욱 안정적으로 하기로 하였으며, 추가로 성능향상에 도움이 되는 방법들을 모색해 나갈 것이다.


## [캐시 본문 바로가기](https://github.com/chill-jo/SURMILE/wiki/Decision-Log-%E2%80%90-Cache)