## 도입이유:

### Spring AI 도입 배경

- **사용자 친화적**: 단순하게 리스트로 작성된 정적 FAQ보다 대화형 질의응답을 통해 사용자 질문 의도를 빠르게 포착하고 이에 맞는 답변 생성 가능
- **운영 유연성**: 벡터스토어로 운영 정책&앱 사용 가이드를 문서화해두면 콘텐츠 변경 시 재배포 없이 인덱스 갱신만으로 최신화 가능

### **문제 시나리오**

```
시나리오: 사용자가 앱 이용 정보를 FAQ에서 직접 검색
1. 사용자A: "문제는 몇번 생성할 수 있나요?"을 검색
2. 설문 작성에 관련된 FAQ에는 "설문", "질문" 키워드를 사용하고 있어
   "문제" 동의어 매칭 실패
3. 결과: 답을 못 찾고 이탈 → 사용자 불편 / 문의 증가
```

***

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- **앱 안내 자동화**: “회원가입 필요 여부”, “설문 출제 권한”, “참여/배포 방법” 등 운영 정책/이용 가이드를 언제든 제공
- **사용자 경험 보호**: 안전하고 쾌적한 참여 환경 보장
- **허위 정보 방지**: Vectorstore 내 문서에서 찾은 정보만 말하도록 제한, 운영 정책 일관성 확보

### 기술적 요구사항

- **AI 할루시네이션 방어**: 근거를 찾지 못했을 시 답변 거절/대체.
- **RAG 패턴**: 관련 문서 검색 → Prompt 구성 → LLM 답변
- **벡터스토어**: 운영 가이드에 관한 문서를 저장할 DB

***

### Spring AI 기반 챗봇 구현

```
@Service
@RequiredArgsConstructor
public class ChatService {
    private final ChatClient chatClient;
    private final DocumentSearcher searcher;
    private final ChatPromptTemplate promptTemplate;

    /**
     * 사용자의 질문을 받아, 내부 지식을 문서로 보강하여 답변을 생성한다.
     *
     * @param question 사용자가 챗봇에 입력한 질문
     * @return 모델이 생성한 답변 텍스트
     */
    @Transactional
    public String chat(String question) {
        // 1) VectorStore에서 관련 문서 검색
        // - topK = 4: 상위 4개 문서
        // - similarityThreshold = 0.3: 문서 유사성 필터링 임계값
        List<Document> docs = searcher.search(question, 4, 0.3);

        // 2) 검색 결과 문서들의 본문을 하나의 컨텍스트 문자열로 합치기
        // --- 구분선을 넣어 모델이 출처 구분을 하기 쉽게 한다.
        String context = docs.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n---\n"));

        // 3) 프롬프트 템플릿에 컨텍스트와 질문을 주입하여 Prompt 객체 생성
        Prompt prompt = promptTemplate.build(context, question);

        // 4) 모델 호출 → 결과 컨텐츠만 추출하여 반환
        return chatClient
                .prompt(prompt) // Prompt 설정
                .call()  // 호출
                .content(); // 최종 답변 텍스트
    }
}
```

장점:

- **질문 이해**: 키워드 검색 기반 FAQ와 달리, 사용자가 자유롭게 묻는 질문을 의도/맥락 단위로 파악 가능
- **정확한 운영 정책 안내**: RAG 패턴을 적용해 벡터스토어에 저장된 운영 문서에서만 근거를 찾아 답변 → 할루시네이션 최소화
- **운영 효율성**: 새로운 정책/규정이 생겨도 문서만 추가 후 재인덱싱하면 즉시 반영
- **사용자 경험 향상**: FAQ 문서를 직접 검색하지 않고, 대화형으로 핵심 답변을 바로 얻음

단점:

- **외부 의존성**: OpenAI API 호출 필요 → 네트워크 환경 및 비용 영향
- **할루시네이션 위험**: RAG로 보강했음에도, 모델이 간혹 출처 없는 답변을 생성할 수 있음
- **응답 지연**: 모델 호출로 인한 약간의 응답 지연 발생 가능

선택한 이유 :

> _**정적 FAQ는 검색 한계로 인해 사용자가 원하는 답을 찾지 못할 수 있다. **_ <br>
> _**Spring AI는 RAG 패턴을 통해 앱의 운영 문서에 근거한 정확한 답변을 제공하며,**_ <br>
> _**최신 정책 반영도 쉽다. 이는 사용자 경험 개선, 운영 효율성 확보를 동시에 달성할.**_ <br>
> _**수 있는 최적의 선택이다.**_ <br>

***

## 구현 세부사항

### 1. ChatClient 및 EmbeddingModel 설정
```
@Configuration
public class ChatClientConfig {
    @Bean
    public ChatClient chatClient(ChatClient.Builder chatClientBuilder) {
        return chatClientBuilder.build();
    }
}
```
```
@Configuration
public class EmbeddingModelConfig {
    @Bean
    // SimpleVectorStore: In-memory VectorStore(영속 x). 실제 운영 시에는 외부 스토리지 연동 고려.
    VectorStore vectorStore(EmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }
}
```
- ChatClient : AI 모델 호출 API
- EmbeddingModel : 임베딩 모델 및 벡터스토어 설정
    - Spring AI의 EmbeddingModel을 주입받아 벡터스토어를 구성
    - 우리 프로젝트에서는 In-memory 기반 Simple Vectorstore 사용

### 2. 프롬프트 템플릿 설계
```
@Component
public class ChatPromptTemplate {
    private static final String chatPrompt = """
            You are a guide chatbot for a survey application.
            Answer only based on the internal documents provided below.
            You must always ground your answers in the given context, and if you don’t know, say that you don’t know.
            Always respond concisely in Korean.
            
            If the user asks greetings or about the chatbot itself
            (for example: "안녕", "너는 누구야?", "역할이 뭐야?"),
            you should briefly introduce your role.
            (e.g., "저는 설문조사 앱 '써마일'의 운영 정책과 사용 방법을 안내하는 챗봇입니다.")
            
            For questions unrelated to the documents, always answer exactly as follows:
            "해당 질문에는 답변할 수 없습니다."

            Context: {context}
            Question: {question}
            """;

    // Spring AI의 PromptTemplate 객체로 컴파일
    private final PromptTemplate template = new PromptTemplate(chatPrompt);

    // 주어진 context와 question을 바인딩하여 Prompt 객체 생성
    public Prompt build(String context, String question) {
        return template.create(Map.of("context", context, "question", question));
    }
}
```
- RAG로 검색된 컨텍스트(문서 내용)와 사용자 질문을 합쳐서 Prompt 객체를 생성하는 템플릿
- 모델이 불필요하게 외부 지식을 생성하지 않고, 앱 운영 정책에 맞는 답변만 하도록 지침
- 결과는 간단한 한국어로 반환

### 3. 문서 검색 기능 구현
```
@Component
@RequiredArgsConstructor
public class DocumentSearcher {
    private final VectorStore vectorStore;

    /**
     * 질의(query)를 임베딩하여 벡터 검색을 수행한다.
     *
     * @param query 사용자 질문(텍스트)
     * @param topK 상위 몇 개의 문서를 가져올지
     * @param similarityThreshold 유사도 필터링(범위 0~1)
     * @return 검색된 문서 리스트(관련도 순)
     */
    public List<Document> search(String query, int topK, double similarityThreshold) {
        return vectorStore.similaritySearch(
                SearchRequest.builder()
                        .query(query)
                        .topK(topK)
                        .similarityThreshold(similarityThreshold)
                        .build()
        );
    }
}
```
- 사용자 질문을 임베딩하여 벡터 검색을 수행
- 가져올 관련도 높은 상위 문서 갯수, 유사도 필터링을 통해 검색된 문서 리스트 반환

### 4. 결과 반환
```
@Transactional
    public String chat(String question) {
        // 1) VectorStore에서 관련 문서 검색
        // - topK = 4: 상위 4개 문서
        // - similarityThreshold = 0.3: 문서 유사성 필터링 임계값
        List<Document> docs = searcher.search(question, 4, 0.3);

        // 2) 검색 결과 문서들의 본문을 하나의 컨텍스트 문자열로 합치기
        // --- 구분선을 넣어 모델이 출처 구분을 하기 쉽게 한다.
        String context = docs.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n---\n"));

        // 3) 프롬프트 템플릿에 컨텍스트와 질문을 주입하여 Prompt 객체 생성
        Prompt prompt = promptTemplate.build(context, question);

        // 4) 모델 호출 → 결과 컨텐츠만 추출하여 반환
        return chatClient
                .prompt(prompt) // Prompt 설정
                .call()  // 호출
                .content(); // 최종 답변 텍스트
    }
```
- 관련 문서 검색 후 프롬프트 객체 생성
- 프롬프트 바탕으로 AI가 답변 반환

### 5. 초기 문서 삽입
```
// 초기 요구사항 문서 등록
	@PostConstruct
	public void loadInitialDocuments() {
		initialDocumentSaver.loadInitialDocuments();
	}
```
```
@Async
	public void loadInitialDocuments() {
		List<Document> documents = List.of(
			new Document("출제자는 회원 가입 시 출제자로 선택해야 설문조사 등록 등 출제자의 기능을 이용할 수 있습니다."),
			new Document("설문은 최소 10명의 참여 인원을 설정해야 하며, 포인트 예산은 선차감됩니다."),
			new Document("참여자는 동일 설문에 1회만 참여할 수 있습니다."),
```
- 앱 실행 시 초기 문서 등록

***

## 검증 결과

### 부적절 콘텐츠 검증 시나리오
```
- 질문 입력 -> 맥락 파악 후 관련 답변 생성
```
### 검증 테스트

1. 포인트 정책에 대한 질문 생성 <br>
![포인트질문생성](https://github.com/user-attachments/assets/44d769e8-44ea-41fc-8842-ca54203a02d9) <br> <br>
2. 포인트 정책 관련 문서 탐색 후 답변 생성 <br>
![포인트답변생성](https://github.com/user-attachments/assets/d41a40b7-23ea-43a5-b8f5-bdf0ee405df4) <br> <br>

***

## 배운 점

- **RAG 패턴의 효과**: 정적 FAQ보다 훨씬 유연하게 사용자의 질의를 처리할 수 있었고, 출처 기반 답변으로 신뢰성을 높일 수 있었다.
- **벡터스토어를 사용한 문서 저장**: 새로운 정책이나 가이드라인이 생겨도 코드 수정 없이 문서로 반영 가능해 운영 효율성을 확보할 수 있었다.

## 개선할 점

- **성능 최적화 필요**: 인 메모리 기반 Simple Vectorstore는 문서량이 많지 않은 운영 초기에는 충분하지만, 운영 정책/가이드가 추가되며 문서가 늘어나면 **검색 속도와 정확도가 저하**될 우려가 있다. 
→ **외부 VectorDB(pgvector, ElasticSearch, Redis Vectorstore 등)** 고려 필요.
- **응답 지연 최소화**:  jMeter로 응답 시간을 측정한 결과 평균 약 3초 정도 소요되었다. 외부 API를 사용하는 특성 상 지연이 생길 수 밖에 없으나 일반 API 쿼리(1초 내외) 대비 느리게 체감되는 것은 사실이다.
→ 동일하거나 유사한 질문 반복 시 **검색 결과 캐싱 적용**
→ 불필요한 토큰(내용)을 제거하여 **프롬프트 최적화**

