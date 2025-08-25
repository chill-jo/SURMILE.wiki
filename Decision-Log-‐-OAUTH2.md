## 도입 이유 :

### 도입 배경

- 자체 로그인만으로는 **보안 리스크(비밀번호 저장/관리)** 가 크고, UX도 불편함.
- 이미 대중적으로 검증된 **Google, Kakao 계정 기반 로그인**을 도입해 **보안성과 편의성**을 동시에 확보.
- 특히 설문 서비스 특성상 **가입 장벽을 낮추고 빠른 진입**을 유도하는 게 중요했음.

---

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- 다양한 OAuth2 Provider 확장 가능성 확보 (Google, Kakao → Naver, Apple 등)
- 가입 시 최소한의 정보만 요구 (이메일/닉네임 정도)

### 기술적 요구사항
- Spring Security + OAuth2 Client로 **구글/카카오 OAuth2 연동**.
- 로그인 성공 후, DB에 해당 이메일 존재 여부 확인 →
    - 있으면 로그인 처리
    - 없으면 신규 회원 등록으로 분기
- JWT 발급 연동
- Redirect URI를 서비스 도메인에 맞게 별도 등록해서 보안 강화.

***

### 대안과 비교

자체 로그인:

- 비밀번호 관리, 암호화, 보안 사고 대응까지 직접 책임져야 해서 부담 증가

Session 기반 인증:

- 단일 서버 환경에서는 가능하지만 스케일아웃(확장성) 제약

OAuth2:

- 검증된 프로바이더에 위임
- 개발 복잡도는 조금 늘지만 **보안/신뢰성** 측면에서 더 유리.

***

## 구글 소셜 로그인 흐름
![소셜로그인흐름사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/7/1.png) <br> <br>

***

### 구현 세부사항

## 1. 초기 설정 단계

**application.yml** 파일에 구글 OAuth2 설정
```
spring:
security:
oauth2:
client:
registration:
google:
client-id: your-google-client-id
client-secret: your-google-client-secret
redirect-uri: http://localhost:8080/login/oauth2/code/google
scope: profile, email
```
redirect-uri:  구글이 인증 후 사용자를 돌려보낼 주소 <br><br>

## 2. 사용자 액션

**index.html**에 있는 버튼을 사용자가 클릭

```
<a href="/oauth2/authorization/google">구글 로그인</a>
```

`/oauth2/authorization/google:` Spring Security가 자동으로 제공하는 OAuth2 시작점 <br><br>

## 3. Spring Boot의 자동 처리

**Spring Security**가 `/oauth2/authorization/google` 요청을 받음

⬇️

**application.yml**에서 구글 OAuth2 설정을 읽어옴

⬇️

구글 인증 서버로 리다이렉트 URL 생성 (client-id, redirect-uri 등 포함)

⬇️

사용자를 구글 로그인 페이지로 **자동 리다이렉트** <br><br>

## 4. 구글에서의 인증

사용자가 구글 로그인 페이지에서 아이디/패스워드 입력

⬇️

권한 승인 (앱이 프로필, 이메일 정보에 접근하는 것을 허용)

⬇️

구글이 yml에 설정된 `redirect-uri`로 사용자를 돌려보냄 <br><br>


## 5. 콜백 처리

구글이 사용자를 `http://localhost:8080/login/oauth2/code/google?code=인증코드` 이런 식으로 돌려보내면

⬇️

1. **Spring Security**가 자동으로 이 요청을 받음
2. 인증 코드를 액세스 토큰으로 교환
3. 액세스 토큰으로 구글에서 사용자 정보를 가져옴
4. 사용자 세션을 생성
5. 기본적으로 `/` (홈페이지)로 리다이렉트 <br> <br>

## 핵심 포인트

**yml 파일의 역할이 중요**

> - `redirect-uri`**는 구글에게 "인증 완료되면 이 주소로 사용자 돌려보내"라고 알려주는 설정**
> - **Spring Security가 이 설정을 읽어서 OAuth2 클라이언트를 자동으로 구성**
> - **개발자가 복잡한 OAuth2 로직을 직접 짤 필요가 없음**