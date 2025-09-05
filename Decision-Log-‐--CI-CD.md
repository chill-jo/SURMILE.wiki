![Deployment Diagram](https://github.com/chill-jo/surveyApp/blob/dev-v3/src/docs/assets/deployment_diagram.png)
Public Subnet과 Private Subnet으로 분리하여 보안 강화. 추후  redis, nginx도 별도로 분리할 수 있음
## 도입 이유

### 도입 배경

- **배포 환경 개선의 필요성**: 기존의 수동 배포는 휴먼에러가 빈번하게 발생하는 부분이었고 서비스를 운영중인 서버라면 사소한 실수로 치명적인 장애가 발생할 수 있는 구조였다. 이는 개발에 집중해야하는 개발자가 배포 관련 에러를 수정하는데 오랜 시간을 낭비하게 했고, 수동 배포를 할 때마다 모두에게 불안과 걱정을 가져다 주었다.
- 도입시 밝은 미래: 이러한 불편하고 불안한 환경에서 처음 세팅만 잘해놓으면 push부터 배포까지 자동으로 할 수 있는 CI/CD 파이프라인 개념이 등장했고, 이는 배포를 하는 어느 조직에서나 쌍수를 들고 환영할 만한 일이었기 때문에 당연히 우리 팀도 프로젝트에 적용하기로 하였다.

---

## 요구사항

### 기술적 요구사항

- 자동화: 개발자는 개발만하고 배포는 시스템이 알아서 하는 구조
- 안전성: 배포 과정 중 문제가 발생하면 중단
- 신속성: 수동 배포에 들이는 시간보다 오래걸리면 안됨

## 구현 과정 - Github Actions 사용

1. Actions만을 사용한 배포 <br> <br>
![actions만사용배포흐름사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/1.png) <br> <br>

> 자동 배포로 전환하는 것이 1차 목표이기 때문에, Actions를 먼저 사용해 보고 학습하는 것에 중점을 두었음

![actions스크립트사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/2.png) <br> <br>
- 장점 : 더 이상 수동 배포를 하지 않아도 됨
- 단점 : 처음 배포 환경을 구축하는데 어렵고 오랜 시간이 걸림, 서버 구동에 필요한 여러 의존성을 서버에서 직접 설치, 설정해야함. 환경에 따른 제약을 많이 받기 때문에 분산 서비스 구조에서는 동일한 환경을 구축하기 까다로움

2. Actions + Docker 환경에 배포 <br> <br>
![actions+docker배포흐름사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/3.png) <br> <br>
> Actions만 사용할 때의 환경 구성이 복잡하고 분산 구조에서 구축할 시 불리하기 때문에 추후 분산 구조로 변경할 가능성을 염두에 두고 
> 일관적인 환경을 제공하는 Docker를 사용하여 구축하게 되었음 

<br> 

![dockercompose파일사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/4.png) <br> <br>

- 장점: 도커 이미지로 배포, 실행하며 도커 컴포즈로 추가 인프라 서비스까지 동시에 실행하고 관리할 수 있어 편리함. 일관적인 환경을 제공하기 때문에 분산 서비스에서 사용하기 좋음
- 단점: 도커 파일, 도커 컴포즈 파일을 만들어야 하고, 사용 방법이 어려워 학습과 숙달이 필요함. 도커 컨테이너에 대한 이해가 필요함
3. Test-coverage
> CI 과정에서 PR 등록 시 test 후 test-coverage를 산출하여 comment로 등록하게 함.
> 그 이후 push가 되면 deploy workflow 과정이 진행 됨.

<br> 

![test-coverage workflow파일](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/5.png) <br> 

<br>

![깃헙커버리지코멘트사진](https://github.com/chill-jo/surveyApp/blob/dev-v2/src/docs/assets/decision-log/9/6.png) <br>

 <br>

- 장점: PR 등록 시 최신 테스트 커버리지를 확인할 수 있고 관리할 수 있음.
- 단점: PR 등록 할때마다 test를 수행하므로 비용이 소모됨. CI의 build 과정과 test가 중복되어 효율이 떨어짐.

***

## 추후 개선 방향

- 분산 서버 환경으로 바뀌면 각 서버에 배포를 하기 위해 공유 스토리지(AWS S3 등)를 추가할 수 있음
- 공유 스토리지로 배포가 되면 각 서버에서 공유 스토리지에 들어와 최신 파일을 가져가서 배포하는 방식으로 변경
- 서버 보안 강화를 위해 클라이언트가 직접 접근하는 서버 어플리케이션 외에 접근하면 안되는 인프라들을 외부 접근 불가능한 다른 서버로 각각 분리하여 보안을 강화할 수 있음

***

## 배운점

- CI, CD의 개념, 배포 자동화 하는 방법
- 리눅스 서버의 구조, 명령어 사용법
- 도커 개념과 특징, 사용하는 방법
- 분산 서버 환경에 대한 이해, 보안에 대한 중요성





