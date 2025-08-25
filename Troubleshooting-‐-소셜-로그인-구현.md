### **1. 문제 상황**

- **구글/카카오 로그인 후 401 오류 또는 `/login-fail`로 무한 루프**
- **카카오 KOE205 에러**: Redirect URI/플랫폼 도메인 불일치
- **구글 redirect_uri_mismatch**: 콘솔 등록 URI 오탈자
- **기존 User 엔티티 호환성 문제**: provider/providerId 누락으로 인한 충돌

***

<br>


### **2. 원인 분석**

### 2.1 Spring Security 설정 문제
```
// 문제가 되었던 기본 설정
@Override
protected void configure(HttpSecurity http) throws Exception {
    http.oauth2Login()
        .defaultSuccessUrl("/");
        *// 단순 리다이렉트만 수행*

}
```

- `defaultSuccessUrl`만 사용하여 **JWT 발급 및 회원가입 분기 로직이 누락**
- 소셜 로그인 성공 후 토큰 발급 없이 메인 페이지로만 이동

### 2.2 JwtFilter 화이트리스트 누락

```
// 문제: OAuth2 콜백 경로가 JWT 필터를 거쳐서 401 발생
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    String path = request.getRequestURI();
    // /oauth2/**, /login/oauth2/** 경로가 빠져있음
    return path.startsWith("/api/auth/");
}
```

```
<!-- 잘못된 방식: 구글 OAuth2 URL을 직접 호출 -->
<button class="google"
        onclick="location.href='https://accounts.google.com/o/oauth2/v2/auth?client_id=327848907069-5vcnae83kl65h92emqnqhm36b2gtg70s.apps.googleusercontent.com&redirect_uri=https://xn--hz2b19osld.o-r.kr/login/oauth2/code/google&response_type=code&scope=email%20profile'">
    Google 로그인
</button>
```

**문제점**

- Spring Security의 OAuth2 자동 설정을 우회
- CSRF 토큰, state 파라미터 누락으로 보안 취약
- application.yml 설정과 불일치 가능성

### 2.4 User 엔티티 호환성 문제
```
// 기존 일반 로그인용 User 엔티티
public class User extends BaseEntity {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;

	@Column(nullable = false, unique = true)
	private String email;

	@Column(nullable = false)
	private String password;

	@Column(nullable = false, length = 10)
	private String name;

	@Column(nullable = false, unique = true)
	private String nickname;

	@Column(nullable = false)
	@Enumerated(value = EnumType.STRING)
	private UserRoleEnum userRole;

	// 소셜 로그인 provider (google, kakao 등)
//	@Column(length = 20)
//	private String provider;

	// 소셜 로그인 providerId (해당 provider의 고유 ID)
//	@Column(length = 50)
//	private String providerId;
```

- **일반 로그인**: provider/providerId가 null → 소셜 로그인 사용자와 구분 불가
- **소셜 로그인**: password가 null → 일반 로그인 검증 시 오류

***

<br>


### 3. 해결 과정

### 3.1 Custom OAuth2SuccessHandler 구현

```
@Component
private String successRedirectUri = "https://surmile.o-r.kr";

	@Override
	public void onAuthenticationSuccess(HttpServletRequest request,
                                        HttpServletResponse response,
                                        Authentication authentication) throws IOException {

		CustomOauth2UserDetails principal = (CustomOauth2UserDetails)authentication.getPrincipal();
		User user = principal.getUser();

		// 1) JWT 발급 (UserRoleEnum 그대로 넘김)
		String rawAccessToken = jwtUtil.createAccessToken(user.getId(), user.getUserRole());
		String rawRefreshToken = jwtUtil.createRefreshToken(user.getId());

		// 2) 프론트로 넘길 땐 "Bearer " 제거
		String accessToken = jwtUtil.substringToken(rawAccessToken);
		String refreshToken = jwtUtil.substringToken(rawRefreshToken);

		// 3) 리다이렉트 (프론트에서 localStorage 등 보관 후 Authorization 헤더로 사용)
		String redirect = successRedirectUri
			+ "?at=" + URLEncoder.encode(accessToken, StandardCharsets.UTF_8)
			+ "&rt=" + URLEncoder.encode(refreshToken, StandardCharsets.UTF_8)
			+ "&nickname=" + URLEncoder.encode(user.getNickname(), StandardCharsets.UTF_8);

		log.info("OAuth2 success: userId={}, email={}, redirect={}", user.getId(), user.getEmail(), successRedirectUri);
		response.sendRedirect(redirect);
	}
```

### 3.2 JwtFilter 화이트리스트 추가

```
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    String path = request.getRequestURI();
    return path.startsWith("/api/auth/") ||
           path.startsWith("/oauth2/") ||           // OAuth2 시작점
           path.startsWith("/login/oauth2/") ||     // OAuth2 콜백
           path.startsWith("/register");            // 회원가입 페이지
}
```

### 3.3 올바른 소셜 로그인 버튼
```
<!-- 올바른 방식: Spring Security OAuth2 엔드포인트 사용 -->
<button class="google" onclick="location.href='/oauth2/authorization/google'">
    Google 로그인
</button>

<button class="kakao" onclick="location.href='/oauth2/authorization/kakao'">
    카카오 로그인
</button>
```

### 3.4 User 엔티티 개선 방안

### 방안 1: 단일 엔티티 + Nullable 필드

```
@Entity
public class User extends BaseEntity {
    @Column(nullable = false, unique = true)
    private String email;
    
    @Column(nullable = true)  // 소셜 로그인 시 null 허용
    private String password;
    
    @Column(length = 20)
    private String provider;  // "local", "google", "kakao"
    
    @Column(length = 50)
    private String providerId;  // 소셜 로그인 고유 ID
    
    // 로그인 타입 확인 메서드
    public boolean isSocialLogin() {
        return provider != null && !provider.equals("local");
    }
}
```

### 방안 2: 엔티티 분리
```
// 공통 사용자 정보
@Entity
public class User extends BaseEntity {
    private String email;
    private String nickname;
    private UserRoleEnum userRole;
}

// 일반 로그인 정보
@Entity
public class LocalAuth {
    @OneToOne
    private User user;
    private String password;
}

// 소셜 로그인 정보  
@Entity
public class SocialAuth {
    @OneToOne
    private User user;
    private String provider;
    private String providerId;
}
```

### 3.5 OAuth2 콘솔 설정 정리

### 구글 클라우드 콘솔

```
승인된 리디렉션 URI:
- http://localhost:8080/login/oauth2/code/google
https://surmile.o-r.kr/login/oauth2/code/google
```

### 카카오 개발자 센터
```
Redirect URI:
- http://localhost:8080/login/oauth2/code/kakao
https://surmile.o-r.kr/login/oauth2/code/google

동의항목 활성화:
- 닉네임 (필수)
- 카카오계정(이메일) (필수)
- 프로필 이미지 (선택)
```

<br>

![oauth2사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/troubleshooting/4/1.png) <br>

<br>

## 4. 앞으로의 구현

### 4.1 정상 플로우

1. **기존 회원**: 소셜 로그인 → JWT 발급 → 메인 페이지
2. **신규 회원**: 소셜 로그인 → `/register?state=...` → 회원가입 완료 → JWT 발급 → 메인 페이지

### 4.2 User 엔티티 설계 시 처음부터 소셜 로그인 고려
```

@Entity
public class User {
*// 공통 필드*

private String email;
    private String nickname;

*// 소셜 로그인 대응*

private String provider;

*// null이면 일반 로그인*

private String providerId;

*// 소셜 로그인 시 고유 ID*

*// 일반 로그인 대응*

@Column(nullable = true)
    private String password;

*// 소셜 로그인 시 null*

}
```




