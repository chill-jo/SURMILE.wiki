Cache 도입 배경
- 비즈니스 크리티컬: 느린 응답 속도로 사용자 만족도 저하되어 이탈 발생할 수 있음
- 서버 안정성 위험: 느린 속도로 인해 트래픽이 누적되어 서버에 부하가 걸릴 수 있음
- 확장성 고려: 분산환경으로 확장을 고려하여 외부 인프라 Redis를 도입하기로 결정
문제 시나리오

```
테스트 시나리오: 이벤트로 인해 트래픽이 순간적으로 급증할 수 있기에 부하테스트 진행
- 스파이크 테스트
- 부하 테스트
- 내구성 테스트
1. 스파이크 테스트로 순간적으로 처리 가능한 최대 트래픽 수 확인
2. 부하 테스트로 지속 처리 가능한 트래픽 수 확인
3. 내구성 테스트로 서버 내구성 확인
```
각 테스트마다 캐시 적용 전, 후 측정

1. 캐시 적용 전: 모든 설문 시작 요청을 처리하는데 걸린 시간, TPS
2. 캐시 적용 후: 모든 설문 시작 요청을 처리하는데 걸린 시간, TPS
3. 결과: 캐시 적용 전과 후를 비교하여 성능향상도를 체크

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- 사용자 경험: 서비스 품질로 인해 만족도가 떨어지면 안됨
- 성능: 즉시 처리되어 즉시 반환되어야 함

### 기술적 요구사항

- 확장성: 분산 서버 환경에서도 동일하게 동작하도록 외부 인프라 적용
- 성능: 스레드, 커넥션이 허용하는 한 요청을 최대한 빠르게 처리
- 정합성: 정책상 DB 데이터 수정이 불가하므로 성능 위주의 Cache-Aside 전략 적용
- 유지보수성: 추후 Cache 로직, 환경 변경을 고려하여 Spring Cache를 적용

***

### MemCached

장점:

- 매우 단순한 키-값에 특화되어 고성능 제공
- 가볍고 메모리 사용량이 적어 효율적
- 간단한 아키텍쳐로 구현 및 관리가 용이

단점:

- 다양한 데이터 구조 지원 불가
- 복잡한 연산 지원 불가
- 디스크 저장을 안하여 데이터 유실성 높음

***

### **Redis Lettuce (Spring Boot Default)**

장점:

- 확장성: Spring 내부 Cache가 아닌 외부 인프라를 적용하여 분산 환경에 적용하기 용이
- 유연성: 지원하는 자료구조가 다양함, Json 데이터 객체 저장을 지원
- 영속성: 주기적으로 DB에 저장이 가능함

단점:

- 성능: MemCached보다 무겁고 메모리 소모가 큼
- 복잡성: 데이터타입 직렬화/역직렬화를 위한 별도의 설정이 필요함

Redis 선택한 이유 :

> **분산 환경에 유리하고, DB에 저장 가능하고, 지원하는 자료구조가 다양하며 사용하기에 편리하며 단점보다 장점이 명확하기 때문에 선택함**
>

## 구현 세부사항

### 1. RedisSerializerConfig 설정

```
@Configuration
public class RedisSerializerConfig {
		// Cache value 값 직렬화/역직렬화를 위한 설정 커스터마이징
    @Bean
    public GenericJackson2JsonRedisSerializer genericJackson2JsonRedisSerializer() {
        
        ObjectMapper objectMapper = new ObjectMapper();
        
				// value 데이터타입 역직렬화 지원 
        objectMapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL
        );
        
				// LocalDateTime 직렬화 지원
        objectMapper.registerModule(new JavaTimeModule()); 
        objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

        return new GenericJackson2JsonRedisSerializer(objectMapper);
    }
}
```
2. RedisCacheConfig 설정
```
@Configuration
@EnableCaching
public class RedisCacheConfig {
    @Value("환경파일에 설정된 시간")
    private int defaultTtl;

		// Spring Cache를 Redis로 사용하기 위한 RedisCacheManager 설정
    @Bean
    public RedisCacheManager redisCacheManager(
            RedisConnectionFactory redisConnectionFactory,
            GenericJackson2JsonRedisSerializer genericJackson2JsonRedisSerializer
    ) {
		    // 저장될 캐시 데이터 설정
        RedisCacheConfiguration redisCacheConfiguration = RedisCacheConfiguration.defaultCacheConfig()
                .computePrefixWith(cacheName -> cacheName + ":")
                .serializeKeysWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer())
                )
                .serializeValuesWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(genericJackson2JsonRedisSerializer)
                )
                .entryTtl(Duration.ofSeconds(defaultTtl));

        return RedisCacheManager
                .RedisCacheManagerBuilder
                .fromConnectionFactory(redisConnectionFactory)
                .cacheDefaults(redisCacheConfiguration)
                .build();
    }
}
```
3. Spring Cache 사용
```
@Transactional(readOnly = true)
@Cacheable(cacheNames = "survey", key = "#surveyId") // 예시) survey:1
public SurveyQuestionDto startSurvey(Long userId, Long surveyId) {
    userReader.validateUserIdOrThrow(userId);

    Survey survey = surveyQueryService.findSurvey(surveyId);
    surveyValidator.validateStartable(survey);
    surveyAnswerFacade.validateParticipated(userId, surveyId);

    return surveyMapper.toSurveyQuestionDto(survey); // value로 저장
}
```
- 성능 테스트 결과는 별도로 작성

***

## 추후 개선 방향

- 캐시를 적용해도 발생하는 커넥션 풀 부족 에러는 커넥션 풀을 늘리는 방안으로 해결할 수 있음
- 안정적 운영을 위하여 클러스터 환경으로 관리할 수 있음
- 비용적, 성능적인 측면에서 캐시가 과하다고 판단할 경우 변경하거나 삭제할 수 있음

***

## 배운점

> - **Spring Cache와 Redis 사용법**
> - **데이터타입 변환 직렬화/역직렬화 개념**
> - **부하테스트 목표 설정(시나리오)에 따라 다른 테스트 방법**
> - **캐시 적용에 따른 성능 향상도 확인**

## [캐싱 성능 테스트 바로가기](https://github.com/chill-jo/SURMILE/wiki/Performance-Testing-%E2%80%90-%EC%BA%90%EC%8B%9C-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8)