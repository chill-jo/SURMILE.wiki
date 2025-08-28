## 도입 이유 :

### 동시성 제어 도입 배경

- 비즈니스 크리티컬: 설문 참여 인원과 보상이 정해져있기 때문에 오버되면 절대 안됨
- 레이스 컨디션 발생: 이벤트성 설문의 경우 동시간대에 대규모 요청이 시도될 수 있음
- 데이터 무결성 위험: 사용된 포인트와 총 지급된 포인트가 일치하지 않을 수 있음
- 최적의 솔루션 선택: 가장 성능이 뛰어난 해결법을 선택함

### **문제 시나리오**

```
시나리오: 100명에게 5000포인트씩 지급하는 설문 오픈하자마자 500명이 동시 요청
1. Jmeter를 사용하여 테스트한 결과 100개를 초과하여 저장이 된 것을 확인함
2. 비관적 락: 500명이 동시에 설문 응답 요청
3. Lettuce: 500명이 동시에 설문 응답 요청
4. Redisson: 500명이 동시에 설문 응답 요청
```

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- 완벽한 동시성 제어: 금전적 가치의 포인트가 걸린 설문 특성상 응답 초과 방지 필요
- 고객 불편: 서비스 오류로 지급된 포인트를 회수 당하는 불편을 하게 하면 안됨
- 운영회사 손해: 동시성 제어가 안될 경우 운영회사의 손해로 이어질 수 있음

### 기술적 요구사항

- 확장성: 분산 환경에서도 동일하게 동시성 제어가 이루어져야함
- 성능:  처리 속도 성능은 빠르면 좋지만 크게 중요하지 않음
- 안정성: 완벽한 동시성 제어로 최대한 예외 상황이 발생하면 안됨
- 유지보수성: 코드 복잡도 최소화

***

### **비관적 락 (Pessimistic Lock)**

장점:

- DB에 직접 Lock을 거는 형태로 분산 환경에서도 확실하게 동시성 제어가 가능
- 충돌이 빈번할 경우 사전에 충돌을 방지하여 데이터 일관성 유지
- 사용 여부와 범위를 명확하게 관리하여 예상치 못한 문제를 방지할 수 있음

단점:

- 충돌이 드문 상황에서 매번 락을 걸면 관리하는 오버헤드가 성능 저하를 유발할 수 있음
- DB에 직접 락을 걸게 되면 DB 부하가 걸릴 수 있고 서비스에서 장애가 생길 수 있음
- 데드락 발생 가능성이 있으며 대비 방안이 필요함

***

### **Lettuce 분산 락 (Lettuce Distributed Lock)**

장점:

- 다중 서버 대응: 분산 환경에서 동시성 제어
- 높은 성능: 비동기 방식 동작으로 성능이 좋음
- 경량화: 적은 리소스를 사용하여 서버에 부담이 적음

단점:

- 락을 직접 구현해야하고 복잡함
- 스핀락 방식으로 락을 얻지못하면 대기하는데 Redis 서버에 부하를 줄 수 있음
- 네트워크 지연: Redis 통신으로 인한 약간의 지연

***

### **Redisson 분산 락 (Redisson Distributed Lock)**

장점:

- 다중 서버 대응: 분산 환경에서 동시성 제어
- 사용성: 복잡한 기능이 이미 구현되어 있어 사용하기 편함
- 관리성: 락을 획득, 해제 등이 자동으로 관리
- 락이 해제되면 알려주는 Pub/Sub 방식으로 계속 대기하지 않아 Redis 부하가 적음

단점:

- 추가 의존성: 사용하기 위해 별도의 라이브러리를 추가해야
- Lettuce에 비해 리소스 소모가 많음
- 네트워크 지연: Redis 통신으로 인한 약간의 지연

> **Pub/Sub 방식으로 부하가 적고 구현과 관리하기가 쉬우며, 확장성과 성능을 모두 확보할 수 있는 Redisson 분산 락을 선택**
> 

***

## 구현 세부사항

- 추후에 동시성 제어가 필요한 곳이 여러군데로 늘어날 수 있으므로 사용하기 쉽도록 AOP 방식으로 구현함

1. RedissonConfig 설정

```
@Configuration
public class RedissonConfig { // Redisson을 사용하기 위해 설정값 세팅

	@Value("${spring.data.redis.host}")
	private String redisHost;

	@Value("${spring.data.redis.port}")
	private int redisPort;

	@Bean
	public RedissonClient redissonClient() {
		Config config = new Config();

		// 단일 Redis 서버 설정
		config.useSingleServer()
			.setAddress("redis://" + redisHost + ":" + redisPort);

		return Redisson.create(config);
	}

}
```

2-1. AOP로 구현 - LockAnnotation 생성
```
@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface LockAnnotation {
		
		// key를 필수 입력 속성으로 갖는 어노테이션. 나머지는 default 적용
    String key();

    long waitTime() default 5000L;

    long leaseTime() default 1000L;

    TimeUnit timeUnit() default TimeUnit.MILLISECONDS;

}
```
2-2. AOP로 구현 - AopErrorCode 생성
```
@RequiredArgsConstructor
public enum AopErrorCode implements ErrorCode { // 에러코드 커스터마이징

    FAILED_GET_LOCK(HttpStatus.LOCKED, "락 획득 실패했습니다.");

    private final HttpStatus status;

    private final String message;

    @Override
    public String getMessage() {
        return message;
    }

    @Override
    public HttpStatus getStatus() {
        return status;
    }
}
```
2-3. AOP로 구현 - LockAop  생성
```
@Aspect
@Component
@RequiredArgsConstructor
@Order(Ordered.HIGHEST_PRECEDENCE)
public class LockAop { // AOP 생성

    private final RedissonClient redissonClient;
    private final ExpressionParser expressionParser = new SpelExpressionParser();

    @Around("@annotation(LockAnnotation)") // @LockAnnotation 적용
    public Object executeLock(ProceedingJoinPoint joinPoint) throws Throwable {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        LockAnnotation lockAnnotation = method.getAnnotation(LockAnnotation.class);

        String lockKeyExpression = lockAnnotation.key();
        // 키값 SpELParser 연산
        String lockKey = parseKey(lockKeyExpression, signature, joinPoint.getArgs());
        RLock lock = redissonClient.getLock(lockKey);

        try {
            boolean isLocked = lock.tryLock(lockAnnotation.waitTime(), lockAnnotation.leaseTime(), lockAnnotation.timeUnit());

            if (!isLocked) {
		            // 에러코드 사용
                throw new CustomException(AopErrorCode.FAILED_GET_LOCK, "락 획득 실패했습니다. : " + lockKey);
            }
																				// 본문 실행 전 락 획득
            return joinPoint.proceed(); // 본문 service 메서드 실행
        } finally {                     // 본문 실행 후 락 해제
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }

    }

    // key값으로 들어온 SpEL 연산식을 처리하는 SpELParser 메서드
    private String parseKey(String keyExpression, MethodSignature signature, Object[] args) {
        StandardEvaluationContext context = new StandardEvaluationContext();

        // 메소드 파라미터 이름과 값을 컨텍스트에 등록
        String[] parameterNames = signature.getParameterNames();

        if (parameterNames != null) {
            for (int i = 0; i < parameterNames.length; i++) {
                context.setVariable(parameterNames[i], args[i]);
            }
        }

        // SpEL 표현식 평가
        return expressionParser.parseExpression(keyExpression).getValue(context, String.class);
    }

}
```
3. @LockAnnotation 적용
```
@Transactional
// 메서드에 어노테이션 적용
@LockAnnotation(key = "'survey:' + #surveyId") // 문자열 합치는 SpEL 연산
public void saveSurveyAnswer(Long surveyId, SurveyAnswerRequestDto requestDto, Long userId) {

    userReader.validateUserIdOrThrow(userId);
    surveyFacade.validateAndReserveSlot(surveyId, surveyAnswerRepository.countBySurveyId(surveyId));
    surveyFacade.validateSurveyStartable(surveyId);
    surveyAnswerQueryService.validateParticipated(userId, surveyId);

    SurveyAnswer surveyAnswer = surveyAnswerRepository.save(SurveyAnswer.of(surveyId, userId));

    saveAnswerWithStrategy(requestDto, surveyId, surveyAnswer);

    eventPublisher.publishEvent(new SurveyAnswerEvent(
            userId,
            surveyFacade.getPointPerPersonBySurveyId(surveyId),
            surveyAnswer.getId()
    ));

    if (surveyAnswerRepository.countBySurveyId(surveyId) >= surveyFacade.getSurveyInfo(surveyId).getMaxSurveyee()) {
        eventPublisher.publishEvent(new SurveyDoneEvent(surveyId));
    }
}
```

## 배운점

- 동시성의 문제점과 제어의 필요성에 대해 학습하였음
- 락 기술별 장단점, 효과, 구현 방법 등을 학습하였음
- AOP와 SpEL 연산 처리에 대해 학습하였음
- 동시성 제어 테스트 방법에 대해 학습하였음


## [락 성능 테스트 바로가기](https://github.com/chill-jo/SURMILE/wiki/Performance-Testing-%E2%80%90-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4-%ED%85%8C%EC%8A%A4%ED%8A%B8)