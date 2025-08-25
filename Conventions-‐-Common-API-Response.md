## 성공응답
```
{
    "success": true,           // boolean
    "message": "성공 메시지",   // string
    "data": {},               // 실제 데이터 (null 가능)
    "timestamp": "2024-03-21T10:00:00Z"  // ISO 8601 형식
}
```

## 실패응답
```
{
  "success": false,
  "message": "유효하지 않은 토큰입니다.",
  "data": null,
  "timestamp": "2024-03-21T10:00:00Z"
}
```

## 에러코드 ENUM값으로 공통 처리
```
public enum ErrorCode {

    // 공통 에러 정의
    UNEXPECTED_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "알 수 없는 에러가 발생하였습니다."),
    METHOD_NOT_ALLOWED(HttpStatus.METHOD_NOT_ALLOWED, "지원하는 HTTP 메서드가 아닙니다."),
    INVALID_TOKEN(HttpStatus.UNAUTHORIZED, "유효하지 않은 토큰입니다."),
    INVALID_REQUEST(HttpStatus.BAD_REQUEST, "요청 형식이 올바르지 않습니다."),
    VALIDATION_ERROR(HttpStatus.BAD_REQUEST, "입력 값이 유효하지 않습니다."),

```


