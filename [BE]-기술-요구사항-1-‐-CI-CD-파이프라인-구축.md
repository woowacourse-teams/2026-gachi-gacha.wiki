<h2>🔍 배경</h2>
<hr>
<h3><strong>문제 정의</strong></h3>
<p>개발한 서비스를 배포하는 것은 사람이 직접 서버를 구축하고, 서버에 접속해 빌드 파일을 배치하고 실행하는 명령어를 입력할 수 있지만, 매번 사람이 직접 배포 하는 것에 대한 번거로움이 존재한다.</p>
<pre><code class="language-yaml">로컬에서 JAR 빌드
→ EC2로 직접 전달
→ 기존 프로세스 종료
→ 새 JAR 배치
→ 애플리케이션 실행
→ API 동작 확인
</code></pre>
<p>사람이 직접 배포를 매번 하는 것에는 다음의 문제가 있다:</p>
<ul>
<li>배포 담당자의 로컬 환경에 의존한다</li>
<li>휴먼 에러로 명령이나 순서를 실수할 수 있다</li>
<li>배포 결과와 실패 지점을 다른 팀원들도 함께 확인하기 번거롭다</li>
<li>특정 팀원만 배포 방법을 아는 상태가 되기 쉽다</li>
</ul>
<h2>근거</h2>
<ul>
<li>처음에는 로컬에서 JAR를 생성해 EC2로 전달했다.</li>
<li>EC2 내부에서 JAR 실행, 환경변수 파일, systemd를 직접 설정했다.</li>
<li>IAM 권한 부족으로 GitHub Actions의 AWS 직접 접근 방식을 사용할 수 없었다.</li>
<li>Jenkins 및 self-hosted runner를 애플리케이션 서버에 함께 배치한 환경에서는 배포 중 서버 불안정 현상을 관찰했다.</li>
<li><strong>현재 방식에서는 더 작은 EC2에서도 배포 중 서버가 중단되는 현상을 관찰하지 못했다.</strong></li>
</ul>
<h2>가설</h2>
<blockquote>
<p>빌드와 배포절차를 자동화하고, 빌드는 AWS 관리형 컴퓨팅에서 수행하면,</p>
<p>EC2는 완성된 결과물의 실행만 담당하게 하여, 빌드 작업으로 인해 운영 중인 애플리케이션의 CPU와 메모리가 부족해지는 문제를 방지한다.</p>
</blockquote>
<h2>👀 먼저 알아야 할 핵심 개념</h2>
<hr>
<h3>CI가 무엇인가?</h3>
<p><strong>코드가 병합 가능한 상태인지 자동으로 검증하는 과정</strong>이다.</p>
<p>백엔드에서는 Github Actions으로 CI 파이프라인을 수행한다:</p>
<pre><code class="language-yaml">소스 체크아웃
→ Java 21 설정
→ Gradle 빌드
→ 테스트 실행
→ 성공 또는 실패 표시
</code></pre>
<h3>CD가 무엇인가?</h3>
<p>검증된 코드를 <strong>실제 서버에서 실행 가능한 상태로 자동 반영하는 과정</strong>이다.</p>
<p>백엔드에서는 다음 서비스를 사용해 CD 파이프라인을 구축했다:</p>
<ul>
<li><strong><code>CodePipeline</code></strong>
<ul>
<li>전체 CD를 조율한다</li>
</ul>
</li>
<li><strong>관리형 Build 작업</strong>
<ul>
<li>소스를 빌드하고 배포 묶음을 만든다</li>
</ul>
</li>
<li><strong><code>S3 Artifact Store</code></strong>
<ul>
<li>단계 사이에서 전달되는 배포 결과물을 보관한다</li>
</ul>
</li>
<li><strong><code>Code Deploy</code></strong>
<ul>
<li>대상 EC2에 배포를 지시한다</li>
</ul>
</li>
<li><strong><code>systemd</code></strong>
<ul>
<li>Spring Boot 프로세스를 실행하고 비정상 종료 시 재시작한다</li>
</ul>
</li>
</ul>
<h3>Artifact</h3>
<p><strong>빌드 결과로 생성되어 다음 단계에 전달되는 파일 묶음</strong>이다.</p>
<p>현재 배포 Artifact의 구조는 다음과 같다:</p>
<pre><code class="language-yaml">BuildArtifact
├── app.jar
├── appspec.yml
└── scripts/
    ├── stop.sh
    ├── prepare.sh
    ├── install.sh
    ├── start.sh
    └── validate.sh
</code></pre>
<h3>IAM Role</h3>
<p>AWS 서비스가 다른 AWS 리소스에 접근할 때 사용하는 권한이다.</p>
<p>총 3가지의 Role(역할)을 설정해야했다.</p>
<ul>
<li><strong><code>codepipeline-project</code></strong>
<ul>
<li>파이프라인 실행 및 Artifact 전달</li>
</ul>
</li>
<li><strong><code>codedeploy-project</code></strong>
<ul>
<li>CodeDeploy가 대상 EC2를 식별하고 배포</li>
</ul>
</li>
<li><strong><code>ec2-project</code></strong>
<ul>
<li>EC2가 S3의 Artifact를 내려받는 권한</li>
</ul>
</li>
</ul>

<h2>⭐️ 인프라 구조</h2>
<hr>

환경 | EC2 | OS | 사양 | 실행 포트
-- | -- | -- | -- | --
개발 | ec2-gachi-gacha-be-dev | Amazon Linux 2023 ARM64 | t4g.micro | 8080
운영 | ec2-gachi-gacha-be-prod | Amazon Linux 2023 ARM64 | t4g.micro | 8080

> **공통 설정**
> 
> - Java 21 Corretto
> - IAM Instance Role: `ec2-project`
> - CodeDeploy Agent 실행
> - systemd 서비스: `gachigacha-backend`
> - 환경변수 파일: `/etc/gachi-gacha/backend.env`
> - 배포 경로: `/opt/gachi-gacha/backend`
> - 애플리케이션 컨텍스트 경로: `/api/v1`

### **서버 내부 구조**

```yaml
/etc/gachi-gacha/
└── backend.env

/opt/gachi-gacha/backend/
├── releases/
│   ├── 이전-deployment-id/
│   └── 현재-deployment-id/
│       └── app.jar
└── **current**
    └── app.jar

/etc/systemd/system/
└── gachigacha-backend.service
```

**`current`**는 **현재 서버가 실행할 버전을 알려주는 바로가기(심볼릭 링크)**이다 

→ relesase에서 쌓여있는 여러 버전 중에 특정 파일을 바로 직접 실행하는 것이 아니라, 항상 **`current/app.jar`** 를 실행해 current가 가리키고 있는 releases 내부 파일을 실행한다

⇒ 따라서, **새 버전을 배포했을 때 파일을 덮어쓰는게 아닌 current의 연결 대상만 바꾼다**

## 📌 전체 CI/CD 흐름

---

### 인프라 구성도

```mermaid
flowchart LR
    Developer["개발자"] --> GitHub["GitHub 저장소"]

    GitHub --> Actions["GitHub Actions<br/>CI"]
    GitHub --> DevPipeline["개발 CodePipeline<br/>backend-dev"]
    GitHub --> ProdPipeline["운영 CodePipeline<br/>main"]

    DevPipeline --> DevBuild["AWS 관리형 Build 작업"]
    ProdPipeline --> ProdBuild["AWS 관리형 Build 작업"]

    DevBuild --> S3["S3 Artifact Store"]
    ProdBuild --> S3

    S3 --> CodeDeploy["AWS CodeDeploy"]

    CodeDeploy --> DevAgent["개발 EC2<br/>CodeDeploy Agent"]
    CodeDeploy --> ProdAgent["운영 EC2<br/>CodeDeploy Agent"]

    DevAgent --> DevSystemd["systemd<br/>Spring Boot"]
    ProdAgent --> ProdSystemd["systemd<br/>Spring Boot"]
```

### 한 기능의 `개발 → 커밋/푸시 → 운영`에 반영되기까지의 흐름

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/4e9f630e-887f-4af0-9018-665010dba415" />


## CI의 상세 흐름

---

### 실행 조건

```
feature/* → backend-dev PR
backend-dev → main PR
backend-dev 또는 main에 백엔드 변경 반영
```

### 수행 작업

```
GitHub Actions Runner 생성
→ 저장소 Checkout
→ Java 21 설정
→ Gradle 의존성 캐시
→ ./gradlew build
→ 테스트 및 빌드 결과 표시
```

### CI의 책임 범위

CI는 서버에 배포하지 않는다.

```
CI 책임
├── 컴파일 확인
├── 테스트 확인
├── JAR 생성 가능 여부 확인
└── PR 병합 가능 여부 판단

CD 책임
├── 배포할 코드 확보
├── JAR 생성
├── Artifact 구성
├── EC2 배포
└── 실행 및 Health Check
```

같은 `Gradle build`가 CI와 CD에서 실행되더라도 목적이 다르다.

- CI: 변경 사항을 병합해도 되는지 검증
- CD: 실제 서버에 전달할 배포 결과물 생성

## CD 상세 흐름

---

### CodePipeline의 역할

CodePipeline이 직접 빌드하거나 서버를 실행하는 것은 아니다. 다음 단계의 실행 순서를 관리한다.

```
Source
→ Build
→ Deploy
```

### Source 단계

- 개발 파이프라인: `backend-dev`
- 운영 파이프라인: `main`
- 소스 공급자: GitHub OAuth 연동
- 해당 브랜치의 최신 소스를 Artifact로 만든다.

### Build 단계

현재 구성은 별도의 CodeBuild 프로젝트가 아니라 CodePipeline의 관리형 `명령` 작업이다.

Build 단계에서는 다음을 수행한다.

```
Java 21 준비
→ backend 디렉터리 이동
→ Gradle 빌드
→ 실행 가능한 JAR 탐색
→ app.jar로 이름 통일
→ appspec.yml 복사
→ 배포 스크립트 복사
→ BuildArtifact 생성
```

빌드는 EC2가 아닌 AWS 관리형 컴퓨팅 환경에서 수행된다

### S3의 역할

S3는 서비스 이미지를 저장하는 버킷과 배포 Artifact 버킷을 구분한다.

```
techcourse-project-2026
→ 서비스 이미지 등 일반 파일

techcourse-project-2026-artifacts
→ 파이프라인 단계 사이의 빌드 결과물
```

S3는 배포를 실행하지 않는다. 단계 사이의 결과물을 저장하고 전달한다.

### Deploy 단계

CodeDeploy가 다음 정보를 이용해 배포한다.

```
애플리케이션: gachi-gacha-backend

개발 배포 그룹:
gachi-gacha-backend-dev

운영 배포 그룹:
gachi-gacha-backend-prod
```

배포 그룹은 EC2의 `Name` 태그로 대상 서버를 구분한다.

<h3>CodeDeploy의 생명주기</h3>
<img width="400" height="1000" alt="diagram" src="https://github.com/user-attachments/assets/0fa5c3c6-a056-4217-8c8b-3a45fe1b99aa" />


파일 | 역할
-- | --
stop.sh | 기존 systemd 서비스를 중지
prepare.sh | staging 및 release 디렉터리를 준비
install.sh | JAR를 릴리스 디렉터리에 배치하고 current 링크 변경
start.sh | systemd 서비스를 시작
validate.sh | 프로세스와 API 응답 확인

<h2>검토한 대안</h2>

방식 | 장점 | 단점
-- | -- | --
로컬 수동 배포 | 단순하고 초기 설정이 적음 | 담당자 의존, 실수 가능성, 이력 부족
GitHub Actions에서 SSH 배포 | YAML 구성이 비교적 단순 | SSH 키 관리, 서버 접근 권한 필요
애플리케이션 EC2에 Jenkins 설치 | 높은 유연성 | Jenkins 운영 부담, 빌드와 실행 자원 경합
EC2 Self-hosted Runner | GitHub Actions와 통합이 쉬움 | 빌드가 애플리케이션 서버 자원을 사용
CodePipeline·CodeDeploy | 빌드와 실행 분리, 배포 이력과 단계 제공 | 초기 AWS 설정이 복잡하고 서비스 학습 필요


<h2>최종적으로 CodeDeploy + S3 + CodePipeline 선택의 이유</h2>
<blockquote>
<p>제공된 AWS IAM Role과 CodeDeploy 환경을 활용할 수 있었고, GitHub Actions에서 EC2로 직접 SSH 접속하지 않아도 됐다. 또한 빌드는 AWS 관리형 환경에서 수행하고 EC2는 완성된 JAR 실행만 담당하게 하여 소형 인스턴스의 자원 경합을 줄일 수 있다고 판단했다.</p>
</blockquote>
<!-- notionvc: c4876285-1d3e-4a54-9c41-7bcfc8a29eca -->

<h2>적용 결과</h2>
<hr>
<h3>관찰한 사실</h3>
<ul>
<li>
<p>개발 파이프라인의 Source, Build, Deploy 단계가 모두 성공했다.</p>
<p><img src="attachment:6cc9f876-9377-49fc-a58b-01988ab7a227:image.png" alt="image.png"></p>
</li>
<li>
<p>운영 파이프라인의 Source, Build, Deploy 단계가 모두 성공했다.</p>
<p><img src="attachment:bbb9fdef-61ef-4d10-9a91-7e1bd667ab8b:image.png" alt="image.png"></p>
</li>
<li>
<p>CodeDeploy의 모든 Lifecycle Hook이 성공했다.</p>
</li>
<li>
<p>EC2의 <code>current</code> 링크가 새로운 Deployment ID 디렉터리를 가리켰다.</p>
</li>
<li>
<p>systemd 서비스가 <code>active</code> 상태였다.</p>
</li>
<li>
<p>외부 환경에서 개발·운영 API가 HTTP 200을 반환했다.</p>
</li>
<li>
<p>강제로 Java 프로세스를 종료해도 systemd가 새로운 프로세스를 실행했다.</p>
</li>
</ul>
<h3>적용 전후</h3>

구분 | 적용 전 | 적용 후
-- | -- | --
빌드 | 담당자 로컬 | AWS 관리형 환경
파일 전달 | SCP 등 수동 전달 | Pipeline Artifact
서버 재시작 | 수동 명령 | CodeDeploy 스크립트
상태 확인 | 담당자가 직접 확인 | ValidateService 자동 검증
배포 이력 | 별도 기록 필요 | CodePipeline·CodeDeploy 기록
재현성 | 담당자 지식에 의존 | 동일 단계와 스크립트 반복

<p><strong>배운 점</strong></p>
<ul>
<li>CI와 CD가 같은 <code>./gradlew build</code>를 실행해도 책임이 다르다는 것. CI는 병합 가능 여부 판단, CD는 서버에 전달할 산출물 생성. 이 구분이 안 되면 &quot;CI가 배포까지 한다&quot;는 잘못된 모델을 갖게 된다.</li>
<li>배포가 파일 덮어쓰기가 아니라 <code>current</code> 심볼릭 링크 교체라는 점. 릴리스가 디렉터리로 남기 때문에 되돌릴 수 있는 구조가 된다.</li>
<li>IAM Role이 &quot;누가 무엇에 접근하는가&quot;를 서비스 단위로 나눈 것이라는 점. 3개 Role의 역할을 구분하지 못했을 때 배포가 어디서 막혔는지 못 찾았다.</li>
<li>AWS 콘솔에서 성공/실패가 단계별로 남으니, 실패 지점을 팀원 누구나 같은 화면에서 볼 수 있게 됐다.</li>
</ul>
<p><strong>더 학습해야 할 점</strong></p>
<ul>
<li>롤백. 지금은 릴리스가 쌓이기만 하고 이전 버전으로 되돌리는 절차를 정하지 않았다. CodeDeploy의 자동 롤백 설정과 수동 롤백 절차를 정리해야 한다.</li>
<li>무중단 배포. <code>ApplicationStop</code> → <code>ApplicationStart</code> 사이에 다운타임이 존재하는데 실제로 몇 초인지 측정하지 않았다.</li>
<li>파이프라인 설정을 콘솔에서 수작업으로 만들었기 때문에, 팀원이 같은 구성을 다시 만들 수 있는 상태가 아니다. IaC로 관리하는 방법을 학습해야 한다.</li>
<li>배포 실패 시 알림이 없어 콘솔을 직접 봐야 안다.</li>
</ul>
<h3>질문</h3>
<ul>
<li>릴리스 디렉터리와 S3 아티팩트는 어느 주기로 정리하는 게 일반적인가?</li>
</ul>
<!-- notionvc: 02348977-7600-46d0-ab5c-adfd7c423cef -->