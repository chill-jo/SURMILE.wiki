## Git 전략
| main | 배포 브랜치 |
| ---- | ---------- |
| release | 배포 전테스트용 브랜치 (QA 용) |
| dev | 통합 개발 브랜치 |
|feature/issue/이슈번호 | 개인별 담당 기능 작업 브랜치 |

## 커밋 컨벤션
```
feat: 새로운 기능 추가
fix: 버그 수정
refactor: 리팩토링 (기능 변경 X)
test: 테스트 코드 추가/수정
chore: 빌드 설정 변경

docs: 문서 수정 (README 작성 등)
comment: 주석 추가 및 변경
rename: 파일 혹은 폴더명 수정
remove: 파일 삭제
style: 코드 포맷팅, 세미콜론 등 스타일 변경 (논리 변경 X)

merge: 파일 병합
```

## Scope
```
feat(#1): 댓글 목록을 포함하는 게시글 검색 API 구현
fix(#2): 유효하지 못한 게시글 생성 요청의 잘못된 응답 문구 수정
docs(#3): 공통 페이징 응답 구조를 위한 문서 작성
refactor(#4): 불변성을 가져야하는 입력 파라미터에 final 처리
test(#5): Enum으로 정의된 상태 코드의 문서 생성을 위한 TC 작성
style(#6): 명확하지 않은 네이밍으로 인한 공통 요청/응답 객체명 변경
chore(#7): 미 사용 설정 파일 삭제
```

## 커밋 메시지 형식
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
