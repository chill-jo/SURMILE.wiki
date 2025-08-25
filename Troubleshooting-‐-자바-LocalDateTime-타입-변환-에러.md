### **1. 문제 상황**

- Postman으로 요청 테스트를 진행하던 도중 에러 발생
- SerializationException: Could not write JSON: Java 8 date/time type
java.time.LocalDateTime not supported by default

***

### **2. 원인 분석**

- JSON ↔ DTO 직렬화/역직렬화 변환 과정에서 `LocalDateTime` 타입의 데이터가 정상 변환이 안되는 것을 확인
- 기존의 Jackson이 Java 8 이상부터 도입된 `LocalDateTime` 타입 지원을 안하는 것을 확인

***

### 3. 해결과정

- **`jackson-datatype-jsr310`** 라이브러리 추가하여 Jackson이 `LocalDateTime` 타입을 지원
- `ObjectMapper`에 `JavaTimeModule`을 등록하여 `LocalDateTime` 타입에 대한 직렬화/역직렬화를 처리

***

### 4. 결과

- LocalDateTime 타입 변환 불가 문제가 해결되어 정상적으로 변환 되는 것을 확인하였음

***

### 5. 회고

> - JSON 데이터와 Java 객체를 서로 변환하는 Jackson 라이브러리와 핵심 기능을 하는 ObjectMapper 클래스에 대해 학습하게 되는 기회가 되었다.
> - Redis에 캐시 데이터를 저장하면서 비슷한 문제가 발생하였는데 원만하게 해결할 수 있었다.
