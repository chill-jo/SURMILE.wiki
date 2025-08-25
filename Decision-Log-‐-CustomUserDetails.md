## 문제 : Service단 User 조회 전략

### 문제 발생 배경

- MVP 기간 동안 JwtFilter에서 CustomUserDetails를 생성 할 때 이미 UserRepository에서 User객체를 조회하고 있었다.
- Controller나 Service에서 다시 한 번 DB를  호출.
”DB 조회를 줄일 수 있지 않을까? 라는 문제 의식이 생김.

```
 public class ProductController {

   @PreAuthorize("hasRole('ADMIN')")
    @PostMapping
    public ResponseEntity<ApiResponse<ProductCreateResponseDto>> create(@Valid @RequestBody ProductCreateRequestDto dto,
                                                                        @AuthenticationPrincipal CustomUserDetails userDetails) {
        Long userId = userDetails.getId();
        ProductCreateResponseDto product =  productService.createProduct(dto,userId);
        return ResponseEntity.status(HttpStatus.CREATED).body(ApiResponse.success("상품이 생성되었습니다.",product));
    }
        
 public class ProductService { 
        
         @Transactional
    public ProductCreateResponseDto createProduct(ProductCreateRequestDto requestDto, Long userId) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new CustomException(ErrorCode.NOT_FOUND_USER));
}
```
## 의사결정 과정

- user

### 기술적 요구사항

- 데이터 정합성: 로그인한 유저가 보낸 타 API 호출 시 실제 DB 저장 된 값과 일치하는가?
- 인증/인가 vs 도메인 데이터: custom 추가 하기

***

### 고려한 대안

### 1. CustomUserDetails 그대로 활용

```
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService productService;

    @PreAuthorize("hasRole('ADMIN')")
    @PostMapping
    public ResponseEntity<ApiResponse<ProductCreateResponseDto>> create(@Valid @RequestBody ProductCreateRequestDto dto,
                                                                        @AuthenticationPrincipal CustomUserDetails userDetails) {
        ProductCreateResponseDto product = productService.createProduct(dto, userDetails);
        return ResponseEntity.status(HttpStatus.CREATED).body(ApiResponse.success("상품이 생성되었습니다.", product));
    }
}

@Service
public class ProductService {

    private final ProductRepository productRepository;
    private final UserRepository userRepository;
    
    @Transactional
    public ProductCreateResponseDto createProduct(ProductCreateRequestDto requestDto, CustomUserDetails userDetails) {
        User user = userRepository.findById(userDetails.getId())
                .orElseThrow(() -> new CustomException(ErrorCode.NOT_FOUND_USER));

```
방식:

- Controller → Service 호출 시 CustomUserDetails 전체 전달
- Service 계층에서는 userDetails 안의 정보를 직접 활용

장점:

- 불필요한 DB조회를 줄일 수 있다. → 성능 측면 이점
- 로그인 시 영속화된 유저 정보 재사용 가능.

단점:

- CustomUserDetails는 로그인 시점의 스냅샷 데이터이다. 시간이 지난 후에는 최신 상태와 불일치 가능성이 생긴다.
- 연관 엔티티 최신 데이터 보장이 불가능 하다.
- 결과적으로 데이터 정합성, 일관성이 깨질 수 있다.

### 1. 매 요청마다 DB 조회(현 방식 유지)
```
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @PreAuthorize("hasRole('ADMIN')")
    @PostMapping
    public ResponseEntity<ApiResponse<ProductCreateResponseDto>> create(@Valid @RequestBody ProductCreateRequestDto dto,
                                                                        @AuthenticationPrincipal CustomUserDetails userDetails) {
        Long userId = userDetails.getId();
        ProductCreateResponseDto product =  productService.createProduct(dto,userId);
        return ResponseEntity.status(HttpStatus.CREATED).body(ApiResponse.success("상품이 생성되었습니다.",product));
    }
    
@Service
@Transactional(readOnly = true)
public class ProductService {

    private final ProductRepository productRepository;
    private final UserRepository userRepository;
    
    @Transactional
    public ProductCreateResponseDto createProduct(ProductCreateRequestDto requestDto, Long userId) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new CustomException(ErrorCode.NOT_FOUND_USER));
```
방식:

- Controller에선 userId 만 Service로 전달
- Service 내부에서 userRepository.findById()로 호출

장점:

- 항상 최신 유저 정보를 기반으로 로직 수행 가능
- 데이터 정합성. 일관성 보장

단점:

- 요청마다 DB조회 발생 → 비용이 발생하게 된다.
- 여러 Service에서 userRepository 코드 중복 발생.

선택한 이유 :

> _**성능 최적화보다 데이터 정합성과 일관성이 더 중요하다.**_ <br>
> _**따라서 CustomUserDetails는 인증/인가 전용으로 한정하고,**_ <br>
> _**Service단에서는 매 요청마다 DB에서 최신 User 조회를 유지하다.**_ <br>

*** 

## 배운점

- 정합성 > 성능
    - 대부분의 웹 서비스에서 DB조회 비용은 캐시나 인덱스로 완화할 수 있지만, 데이터 정합성이 깨지면 비즈니스 신뢰성에 직접적인 문제가 발생한다.
- 책임 분리
    - CustomUserDetails는 인증/인가 책임을 지는 객체임을 명확히 하고,
    - 비즈니스 로직에서 직접 활용하는 것은 역할 책임에서 넘어서게 된다.

