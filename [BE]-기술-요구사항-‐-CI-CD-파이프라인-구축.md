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
<!-- notionvc: f5e1ed1e-9d1d-4cf8-89c7-b5c304d0eaa2 -->