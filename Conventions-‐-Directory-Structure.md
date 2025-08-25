```
com.example.project
 ├── domain     # 도메인 모듈 계층
 ├── global     # 공통 모듈 계층
 ├── infra      # 인프라 연동 계층
```

## Global package의 하위 depth package
```
global
├── common
├── config
├── error
├── util
├── security
...
```

## Domain package의 하위 depth package
```
domain
├── application
│   ├── usecase
│   ├── facade
├── domain
│   ├── model
│   ├── repository
├── excption
├── presentation
│   ├── dto
...
```
