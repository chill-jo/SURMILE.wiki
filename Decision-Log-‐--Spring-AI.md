# [Moderation](https://github.com/chill-jo/surveyApp/wiki/Decision-Log-%E2%80%90--Spring-AI-%E2%80%90-Moderation)

# [ChatBot](https://github.com/chill-jo/surveyApp/wiki/Decision-Log-%E2%80%90--Spring-AI-%E2%80%90-ChatBot)


## 도입이유:

### Spring AI 도입 배경

- **비즈니스 크리티컬**: 설문 앱은 다양한 연령대와 목적의 사용자가 참여하는 공공 성격의 서비스 → 부적절한 닉네임, 설문 제목, 내용 노출 시 서비스 신뢰도 하락
- **운영 부담 완화**: 관리자가 모든 설문과 활동을 실시간으로 검수하는 것은 불가능 → 자동화된 모니터링 필요
- **확장성 고려**: 사용자가 늘어날수록 모니터링 대상 데이터 급증 → 인력 중심의 감시로는 대응 불가

### **문제 시나리오**

```
시나리오: 사용자가 닉네임 또는 설문을 작성
1. 사용자A: 닉네임 "oo죽인다" → 정상 등록 (관리자 수동 확인 전까지 노출)
2. 사용자B: 설문 제목 "성인물 공유방" 작성 → 즉시 서비스 내 노출
3. 결과: 다른 사용자에게 불쾌감 제공, 서비스 평판 하락
```

***

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- **자동 검열**: 부적절 콘텐츠 실시간 감지 후 DB에 저장. 이후 관리자 확인
- **사용자 경험 보호**: 안전하고 쾌적한 참여 환경 보장
- **서비스 신뢰성 확보**: 건전한 커뮤니티 문화 유지
- **운영 효율화**: 관리자 역할 최소화, 자동화된 선별 시스템 구축

### 기술적 요구사항

- **확장성**: 수천 ~ 수만 건의 설문 및 닉네임 생성 시에도 안정적으로 동작
- **정확성**: 부적절 콘텐츠를 높은 정확도로 탐지
- **유연성**: 욕설, 혐오, 음란 등 다양한 카테고리 규칙 적용 가능
- **통합성**: Spring Boot 앱과 매끄럽게 연동 → API 레벨에서 필터링 가능

***

### Spring AI 기반 콘텐츠 필터링

```
@Service
@RequiredArgsConstructor
public class AiModerationService {
    private final ChatClient chatClient;
    private final AiModerationRepository aiModerationRepository;
    private final AiModerationPromptTemplate moderationPromptTemplate;

    @Transactional
    public AiModerationResult moderate(Long userId, String email, AiModerationTargetType targetType, String content) {
        // 프롬프트 구성
        Prompt prompt = moderationPromptTemplate.build(targetType.name(), content);

        // AI 호출
        String result = chatClient
                .prompt(prompt)
                .call()
                .content()
                .trim()
                .toUpperCase();

        AiModerationResultStatusEnum status = result.startsWith("DENIED") ? AiModerationResultStatusEnum.DENIED : AiModerationResultStatusEnum.APPROVED;

        // 결과가 DENIED면 저장
        if (status == AiModerationResultStatusEnum.DENIED) {
            AiModeration moderation = AiModeration.of(userId, email, targetType, content);
            aiModerationRepository.save(moderation);

            log.warn("Inappropriate content detected. Target={}, Content={}", targetType, content);

            return AiModerationResult.of(moderation.getId(), status);
        }
        log.debug("[AI-MODERATION-APPROVED] targetType={}", targetType);
        return AiModerationResult.of(null, status);
    }
}
```

장점:

- **실시간 감지**: 사용자가 입력한 순간 자동 감지 및 부적절 이벤트 DB 저장 → 추후 관리자 확인 가능
- **다양한 언어/맥락 이해**: 단순 키워드 차단보다 정밀한 분석 가능
- **운영 효율성**: 관리자의 모니터링 부담 대폭 경감
- **확장성**: 새로운 규칙이나 기준을 AI 프롬프트로 쉽게 적용 가능

단점:

- **외부 의존성**: OpenAI API 호출 필요 → 네트워크 환경 및 비용 영향
- **판단 불확실성**: AI의 확률적 판단 → 오탐/미탐 가능
- **응답 지연**: 모델 호출로 인한 약간의 응답 지연 발생 가능

선택한 이유 :

> _**부적절한 활동 감시는 단순한 키워드 차단으로는 한계가 큼.**_ <br>
> _**Spring AI는 맥락 기반 이해를 통해 다양한 유형의 불법/부적절 콘텐츠를 식별할 수 있으며,**_ <br>
> _**서비스 신뢰성과 사용자 경험을 동시에 확보할 수 있는 최적의 선택.**_ <br>

***

## 구현 세부사항

### 1. ChatClient 설정
```
@Configuration
public class ChatClientConfig {
    @Bean
    public ChatClient chatClient(ChatClient.Builder chatClientBuilder) {
        return chatClientBuilder.build();
    }
}
```
- OpenAI 모델 주입

### 2. Prompt 템플릿 설계
```
public class AiModerationPromptTemplate {
    public static final String promptTemplate = """
        당신은 컨텐츠 검열 어시스턴트입니다.
        다음 {targetType}이 부적절한지 판단하세요.

        부적절한 예시에는 다음이 포함됩니다:
        - 심한 욕설("바보", "멍청이" 제외)
        - 혐오 발언
        - 성적인 내용
        - 폭력
        - 불쾌하거나 충격적인 표현

        한 단어로만 응답하세요: APPROVED 또는 DENIED

        컨텐츠: {content}
        """;
}
```
- 맥락 기반으로 AI에게 판단 요청
- 결과는 APPROVED 또는 DENIED로 반환

### 3. 결과 처리
```
// 판정 결과에 따라 DENIED 또는 APPROVED
AiModerationResultStatusEnum status = result.startsWith("DENIED") 
  ? AiModerationResultStatusEnum.DENIED 
  : AiModerationResultStatusEnum.APPROVED;
  
// 결과가 DENIED면 저장
if (status == AiModerationResultStatusEnum.DENIED) {
    AiModeration moderation = AiModeration.of(
      targetType, content);
    aiModerationRepository.save(moderation);

    log.warn("Inappropriate content detected. 
      Target={}, Content={}", targetType, content);

    return AiModerationResult.of(moderation.getId(), status);
}
log.debug("[AI-MODERATION-APPROVED] targetType={}", targetType);
return AiModerationResult.of(null, status);
```
- 판정 결과에 따른 상태 저장
- DENIED 상태일 경우 warn 로그 남기고 DB에 저장

### 4. AI 모더레이션 Facade
```
@Service
@RequiredArgsConstructor
public class AiModerationFacadeImpl implements AiModerationFacade {

    private final AiModerationService moderationService;

    @Override
    public void checkNicknameModeration(String nickname) {
        moderationService.moderate(nickname, AiModerationTargetType.NICKNAME);
    }
}
```
- 도메인 응용계층에서는 **Facade 메서드**만 호출
- `AiModerationTargetType` 으로 감지 대상 구분

### 5. 감지 대상이 있는 도메인에 검증 절차 도입
```
@Transactional
public UserResponseDto updateMyInfo(Long userId, UserRequestDto requestDto){
    User user = findUser(userId);

		// 닉네임 적절성 체크
    aiModerationFacade.checkNicknameModeration(requestDto.getNickname());

    user.updateInfo(requestDto.getEmail(), requestDto.getName(), requestDto.getNickname(), requestDto.getPassword(), passwordEncoder);

    return UserResponseDto.from(user);
}
```

***

## 검증 결과

### 부적절 콘텐츠 검증 시나리오
```
- 욕설 닉네임 입력: 즉시 감시 후 부적절 이벤트 DB에 
- 성인물 관련 설문 제목: 생성 불가
- 정상 텍스트: 통과
```
### 검증 테스트

1. 설문 생성 시 부적절한 제목 및 내용 입력 <br>
![부적절내용사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/2/1.png) <br> <br>
2. 감지한 대상 및 내용을 로그로 출력 <br>
![감지로그사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/2/2.png) <br> <br>
3. Moderation event DB에 저장 <br>
![db저장사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/2/3.png) <br> <br>

***

## 배운 점

- **AI 모더레이션의 가치**: 단순 키워드 필터보다 맥락 이해 능력이 뛰어나, 다양한 변형 표현을 효과적으로 차단할 수 있었다.
- **이중 보안 필요성**: AI가 100% 완벽하지 않기 때문에, 사용자 신고/관리자 검수와 병행해야 안정성 확보 가능할 것 같다.

## 개선할 점

- **실시간 알림 필요성**: AI가 감지한 이벤트를 단순히 DB에 저장하는 데 그치지 않고, 관리자에게 바로 전달되도록 해야 할 것 같다.
- **피드백 반영**: 관리자의 최종 판정을 이벤트 DB에 기록해, 추후 AI가 학습 프롬프트를 개선하는 데 활용할 수 있을 것 같다.


