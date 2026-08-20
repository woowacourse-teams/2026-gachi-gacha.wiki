## 🔍 배경
---

### **문제 정의**

가챠샵 지도 서비스는 "내 위치 기준 반경 N미터 이내 가챠샵 조회"라는 위치 기반 검색 기능이 필수다. 이 기능은 좌표 데이터를 다루는 **공간(GEO) 쿼리**를 요구하는데, 팀이 기존에 익숙하던 RDB(H2/MySQL)만으로 이 요구사항을 충분히 만족시킬 수 있는지가 불분명했다.

```yaml
후보 DB (3개)
→ PostgreSQL (PostGIS 확장)
→ MySQL (Spatial 기능)
→ MongoDB (GeoJSON + 2dsphere)
```

세 DB 모두 공간 데이터를 다룰 수 있다고 알려져 있지만, 다음이 불명확했다.

- 데이터 규모(100건 / 1만 건 / 100만 건)가 커질수록 세 DB의 성능이 어떻게 달라지는지
- 공간 인덱스를 실제로 만들었을 때 정말 효과가 있는지, 얼마나 있는지
- 인덱스를 "만들었다"고 해서 쿼리가 실제로 그 인덱스를 타는지 (안 타면 만든 의미가 없음)
- MySQL+MongoDB 이중 쓰기 같은 다른 팀의 사례처럼, 정합성 관리 비용까지 고려했을 때 어떤 조합이 우리 서비스에 맞는지

<br>

### 근거
- 팀 서비스는 초기 단계라 H2(인메모리)로 개발 중이었고, 실제 배포에는 별도 DB가 필요했다.
- "내 주변 가챠샵" 기능의 스코프가 **반경(radius) 검색** 하나로 확정되어 있었다 (지도 화면 기반 bounding box 검색은 이후 로드맵).
- 커뮤니티/문서 규모, 팀의 러닝커브를 고려했을 때 PostgreSQL·MySQL·MongoDB 세 후보가 모두 현실적인 선택지였다.
- **다만 "커뮤니티가 크다/작다" 같은 정성적 판단만으로는 결정 근거가 부족하다고 판단해, 실제 데이터로 성능 차이를 확인하기로 했다.**

<br>

### 가설
> 공간 인덱스를 적용하면 세 DB 모두 성능이 크게 개선되겠지만, 개선 폭과 쿼리 작성 난이도, 인덱스 생성 비용은 DB마다 다를 것이다.
>
> 우리 서비스가 필요로 하는 쿼리(반경 검색)를 기준으로 실측하면, "커뮤니티가 크다" 같은 막연한 기준이 아니라 **데이터에 근거한 결정**을 내릴 수 있다.

<br>

## 👀 먼저 알아야 할 핵심 개념
---

### Bounding Box vs Radius Search
| | Bounding Box | Radius Search |
|---|---|---|
| 모양 | 사각형 | 원형(중심점 + 반지름) |
| 입력 | 최소/최대 위도·경도 | 중심 좌표 + 거리(m) |
| 전형적 용도 | 지도 화면에 보이는 영역만큼 조회 (줌/스크롤 연동) | "내 주변 N미터 이내" 조회 |
| 판정 방식 | 좌표가 사각형 범위 안에 있는지 | 중심점과의 실제 거리가 반경 이하인지 |

우리 서비스는 **Radius Search만 필요**하다 (지도 화면 연동 검색은 아직 범위 밖).

<br>

### Geometry vs Geography
- **Geometry**: 좌표를 평면(2D 평면 좌표계)으로 취급. 계산이 가볍지만, 지구가 둥글다는 사실을 반영하지 않아 먼 거리에서는 오차가 생길 수 있음(도시 내 반경 검색 정도 거리에서는 사실상 무시할 수준).
- **Geography**: 좌표를 지구 구체 위의 점으로 취급해 실제 거리를 계산. 정확하지만 계산량이 더 많음.

<br>

### 공간 인덱스 (GIST / SPATIAL / 2dsphere)
일반 인덱스가 "값이 정렬된 순서"를 활용한다면, 공간 인덱스는 "좌표들이 공간적으로 가까운 것끼리" 묶어서 탐색 범위를 좁혀준다. DB마다 구현 이름이 다르다.

| DB | 인덱스 이름 | 비고 |
|---|---|---|
| PostgreSQL | GIST | `geography`/`geometry` 컬럼에 생성 |
| MySQL | SPATIAL | R-tree 기반, InnoDB |
| MongoDB | 2dsphere | GeoJSON 문서 전용 |

**주의**: 인덱스를 만들었다고 무조건 쿼리가 그 인덱스를 타는 건 아니다. 쿼리 작성 방식(어떤 함수를 쓰는지, 컬럼을 직접 참조하는지)에 따라 인덱스를 안 타고 그냥 전체 스캔을 하는 경우가 실제로 있었다 (아래 "적용 결과" 참고).

<br>

## 📌 실험 설계
---

### 실험 대상
팀 실제 서비스 저장소와는 **완전히 분리된 벤치마크 전용 환경**을 별도로 구성했다. 실서비스 코드/데이터를 건드리지 않고 안전하게 반복 측정하기 위함이다.

```yaml
benchmark/
├── docker-compose.yml       # postgres(PostGIS), mysql, mongodb, ngrinder
├── scripts/
│   ├── generate_dummy_data.py  # 100 / 10,000 / 1,000,000건 생성 (고정 시드)
│   ├── load_postgres.py
│   ├── load_mysql.py
│   ├── load_mongo.py
│   ├── measure.sh              # curl 기반 mean/p95 측정
│   └── geo-bench.py            # nGrinder 부하테스트 스크립트
└── spring-app/                # 벤치마크 전용 Spring Boot 앱 (PG/MySQL/Mongo 조회 API)
```

<br>

### 실험 흐름
```mermaid
flowchart LR
    Gen["더미데이터 생성<br/>(100 / 1만 / 100만건)"] --> Load["3개 DB에 동일 데이터 적재"]
    Load --> Idx["공간 인덱스 생성<br/>GIST / SPATIAL / 2dsphere"]
    Idx --> App["벤치마크 전용 Spring 앱<br/>(PG·MySQL·Mongo 조회 API)"]
    App --> Measure["측정: curl 스크립트 + nGrinder"]
    Measure --> Result["규모별 Mean/P95 비교표"]
```

<br>

### 더미데이터
- 서울 내 실제 가챠샵 밀집 상권 8곳(홍대·건대·강남·성수 등)을 중심으로 좌표를 분산시킨 **100건 시드 데이터**를 만들고, 이를 노이즈 확장해 **10,000건 / 1,000,000건**을 생성했다.
- 세 DB에 완전히 동일한 데이터를 적재하고, 매장 id·좌표·이름 등이 세 DB 간에 정확히 일치하는지 교차 검증했다.

<br>

### 측정 방식
1. **curl 기반 반복 측정** (`measure.sh`): 각 엔드포인트를 15회 반복 호출해 Mean/P95를 계산. 빠르고 정밀해서 규모별 비교표의 주 데이터로 사용.
2. **nGrinder 부하테스트**: 실제 동시 사용자 부하 상황을 재현해 TPS·에러율까지 함께 확인.

<br>

## nGrinder 실험 상세
---

### nGrinder란
오픈소스 부하 테스트 도구로, Controller(웹 UI + 스케줄링)와 Agent(실제 부하 발생)로 구성된다. 이번 실험에서는 Docker Compose로 Controller/Agent를 함께 띄워 로컬에서 구동했다.

<br>

### 실행 조건

```
Docker Compose로 PostgreSQL·MySQL·MongoDB·nGrinder Controller/Agent 기동
→ 벤치마크 전용 Spring 앱(호스트에서 실행, 8080)에 Agent가 접근
→ 스크립트(geo-bench.py) 실행 → PG/MySQL/Mongo의 bounding box·radius 총 6개 API를
   한 번의 부하테스트 실행에서 동시에 비교
```

<br>

### 스크립트 언어: Jython
초기에 Groovy로 스크립트를 작성했으나, 이 nGrinder 도커 이미지(3.5.8) 조합에서 다음 문제를 연달아 겪었다.

- `HTTPResponse`/`@BeforeProcess`/`@Before`/`@Test`의 정확한 import 경로가 필요했음 (공식 예제와 실제 필요한 import가 다름)
- import를 다 맞춰도 `"Test class can only have one constructor"`라는 JUnit4 러너 자체의 버그로 Groovy 스크립트가 끝내 정상 동작하지 않음

→ **Jython으로 전환 후 정상 동작 확인** (60,200회 요청, 에러 0, TPS 약 1,150 수준의 스모크 테스트로 우선 검증).

<br>

### 그 외 겪은 이슈
- 컨트롤러의 `검증(Validate)` 버튼은 이 도커 이미지 자체의 버그(`NoClassDefFoundError`)로 항상 실패한다. 실제 부하테스트 실행(Agent 경유)은 이 기능과 무관하게 정상 동작하므로 무시하고 진행했다.
- 최초 측정 시 PostgreSQL·MySQL 모두 예상보다 훨씬 느리게 나왔는데, 원인은 **쿼리가 인덱스를 안 타고 있었기 때문**이었다 (아래 "적용 결과" 참고). 이 문제를 고치기 전까지의 수치는 신뢰할 수 없어 전량 재측정했다.

<br>

## k6 실험 상세
---

### k6란
경량 오픈소스 부하 테스트 도구다. JS로 시나리오를 작성해 실행하며, nGrinder처럼 Controller/Agent 인프라를 따로 띄울 필요 없이 바이너리 하나만 설치하면 로컬에서 바로 돌릴 수 있다. nGrinder 실험과는 별개로, 다른 방식(HTTP API 레벨에서 Read/Write를 함께 비교)으로 같은 결론을 한 번 더 검증해보기 위해 추가로 진행했다.

<br>

### 실행 조건
nGrinder 실험(`benchmark/spring-app`)과는 별도로 구성한 환경이다.

```
PostgreSQL(PostGIS) · MySQL(Spatial) · MongoDB(2dsphere)를 각각
독립된 데이터소스로 연결한 Spring Boot 멀티 데이터소스 앱
→ 대전 중심 좌표 기준 반경 데이터 1,000건을 3개 DB에 동일 적재
→ /api/spatial/{postgres|mysql|mongo} 조회(GET)·삽입(POST) API
→ k6 시나리오: 조회 10 VU × 20초 실행 후, 삽입 5 VU × 20초 순차 실행
   (같은 DB 자원을 두 시나리오가 동시에 두들기지 않도록 분리)
```

<br>

### 스크립트 설계와 겪은 이슈
**Spring 멀티 데이터소스 구성에서 생긴 문제들**

nGrinder 실험이 스크립트 언어(Groovy → Jython 전환) 문제였다면, 이쪽은 **PostgreSQL·MySQL·MongoDB 세 데이터소스를 한 Spring Boot 앱에 동시에 연결하는 과정**에서 훨씬 많은 시행착오를 겪었다.

- `spring.datasource.*` 자동 구성이 멀티 데이터소스 프로퍼티 구조를 인식하지 못해 컨텍스트 기동 자체가 실패 → `DataSourceAutoConfiguration`을 제외하고 Java Config로 DataSource·EntityManagerFactory·TransactionManager를 DB별로 직접 등록
- PostgreSQL용 `EntityManagerFactory`의 엔티티 스캔 범위를 프로젝트 전체로 잡는 바람에, MySQL 전용 엔티티(`POINT`, SRID 문법)까지 Postgres 방언으로 DDL을 생성하려다 문법 에러 발생 → DB별 엔티티 패키지를 완전히 분리
- MongoDB Repository가 `JpaRepository`를 잘못 상속해 Mongo 전용 메서드가 JPA 쿼리로 해석되던 문제 → `MongoRepository`로 수정
- 위경도 순서 실수: PostGIS·MySQL의 `Point(x, y)`와 MongoDB `GeoJsonPoint`는 전부 **(경도, 위도)** 순서인데 반대로 넣어서 반경 검색 결과가 0건으로 나오는 문제를 두 번 겪음

**k6 리포트에서 겪은 이슈**

- DB별 응답시간을 분리해서 보려고 커스텀 `Trend` 메트릭(`pg_read_duration_ms` 등)을 만들었는데, `K6_WEB_DASHBOARD_EXPORT`로 뽑은 정적 HTML 리포트에는 MySQL 쪽 커스텀 메트릭이 아예 표시되지 않는 문제 발생 (터미널 요약에는 정상적으로 찍혔음)
- 원인: 커스텀 `Trend`가 `if (res.status === 200)`일 때만 값을 기록하도록 짜여 있어 일부 실패 응답이 누락됐고, 정적 HTML 리포트 템플릿 자체도 커스텀 `Trend`를 항상 온전히 반영하지는 못함
- **해결**: 별도 `Trend` 객체 대신, `http.get()`/`http.post()` 요청에 `tags: { db: 'mysql', type: 'read' }` 형태로 태그를 붙이고 `check()`로 성공 여부를 검증하는 방식으로 전환 → 기본 제공 `http_req_duration` 메트릭에 태그가 실려서 리포트에도 정상적으로 잡히고, `http_req_duration{db:mysql,type:read}` 식으로 DB·유형별 threshold도 세밀하게 걸 수 있게 됨

<br>

### 결과 (더미데이터 50,000건 규모, ms — 리포트 표시 단위는 `/s`로 잘못 나오지만 실제로는 ms)

| 구분 | 지표 | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|---|
| 조회(Read) | avg | 1,950.4 | 2,055.2 | **395.42** |
| | med | 324.14 | 2,146.1 | 317.57 |
| | p95 | 8,006.7 | 2,969.0 | 822.95 |
| | max | 8,007.1 | 2,981.8 | 899.51 |
| 삽입(Write) | avg | 7.26 | 6.72 | **1.90** |
| | p95 | 11.27 | 9.57 | 2.85 |
| | max | 88.42 | 12.74 | 23.35 |

- **50,000건 규모에서는 조회 성능이 세 DB 모두 1,000건 규모 때와 완전히 다른 양상**을 보였다. MongoDB만 상대적으로 낮은 지연(평균 395ms)을 유지했고, PostgreSQL·MySQL은 평균 2초 안팎까지 치솟았다.
- PostgreSQL은 특히 **중앙값(324ms)과 평균(1,950ms)의 격차가 크고, p95·p99·max가 전부 약 8초로 동일**하게 찍혔다 — 대다수 요청은 빠르게 끝나지만 일부 요청이 정확히 같은 상한(약 8초)에서 멈춘 듯한 패턴으로, 커넥션 풀 고갈이나 타임아웃성 병목이 의심되나 이번 실험 범위에서는 원인을 확정하지 못했다.
- **삽입(Write)은 이전 1,000건 규모 때와 같은 방향**으로, MongoDB가 가장 빠르고 PostgreSQL·MySQL은 비슷한 수준(6~7ms대)이었다.
- 조회 성능이 규모가 커지자 급격히 나빠진 것은, 이 k6용 Spring 앱이 `hibernate.hbm2ddl.auto`로 스키마를 자동 생성해 **공간 인덱스가 실제로 쿼리에 사용되는지 검증하지 않았기 때문일 가능성이 높다** — nGrinder 실험에서 "인덱스를 만들었다고 반드시 타는 게 아니다"로 확인했던 것과 정확히 같은 함정에 이 실험도 빠졌을 수 있다는 뜻이다. 이 부분은 `EXPLAIN`으로 재검증하지 않은 채로 남아 있어, 이 표의 조회 성능 수치는 **DB 자체의 우열이 아니라 인덱스 미사용 가능성까지 포함해 참고용으로만** 봐야 한다.

<br>

### 유의사항

- 이 실험은 nGrinder 실험과 **별도의 Spring 앱, 별도의 더미데이터(50,000건 고정)**로 진행했다 — 100/1만/100만 건 규모 비교표와 수치를 직접 합산하지 않고 **보조 검증 자료**로만 취급한다.
- 스키마를 `hibernate.hbm2ddl.auto`로 자동 생성해, 인덱스가 실제로 쿼리에 사용되는지까지는 nGrinder 실험만큼 `EXPLAIN`으로 엄밀히 검증하지 않았다 — 50,000건 규모에서 PostgreSQL·MySQL 조회 지연이 급격히 나빠진 것도 이 검증 공백 때문일 가능성이 있다(위 "겪은 이슈 ②"·결과 해설 참고).
- 정적 HTML 리포트의 Summary 표·Overview 차트가 커스텀 Trend 메트릭의 단위 메타데이터 누락으로 왜곡되어 있었다(위 "겪은 이슈 ②") — 이 문서의 수치는 리포트에 표시된 `/s` 단위를 무시하고, 스크립트가 실제로 기록한 ms 값을 기준으로 옮겨 적었다.
- **삽입(Write) 비교에서는 두 실험(1,000건/50,000건)이 일관되게 MongoDB > PostgreSQL ≈ MySQL 순서**를 보였다는 점, 그리고 nGrinder 실험에서 이미 "PostgreSQL이 인덱스 생성·쿼리 단순성 면에서 MySQL보다 우위"임을 확인했다는 점을 근거로 최종 결론(PostgreSQL 선택)은 유지한다. 다만 이 k6 실험의 **조회 성능 수치 자체는 인덱스 미검증 가능성이 있어 결론의 직접적 근거로는 사용하지 않고**, nGrinder 실험(100/1만/100만 건, `EXPLAIN` 검증 완료)을 1차 근거로 삼는다.

<br>

## 📊 실험 결과
---

### 응답시간 (Mean / P95, ms) — 공간 인덱스 적용 후

| 규모 | 쿼리 | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|---|
| 100건 | bounding box | 7.0 / 10.2 | 11.6 / 21.8 | 4.8 / 6.4 |
| 100건 | radius | 4.0 / 5.2 | 10.0 / 13.1 | 4.8 / 6.1 |
| 10,000건 | bounding box | 12.7 / 14.7 | 12.6 / 11.2 | 7.1 / 9.3 |
| 10,000건 | radius | 7.4 / 11.5 | 14.0 / 19.0 | 7.0 / 11.8 |
| 1,000,000건 | bounding box | 1,805.5 / 2,473.0 | 1,277.9 / 2,063.5 | 3,180.1 / 4,094.8 |
| 1,000,000건 | radius | **1,097.1** / 1,568.9 | 1,308.4 / **1,566.1** | 2,549.1 / 3,314.4 |

- 소~중규모(100건, 1만 건)에서는 세 DB 모두 큰 차이가 없다 (전부 수 ms~수십 ms 수준).
- 100만 건 규모에서 **radius(우리 서비스가 실제로 쓸 쿼리)는 전 구간에서 PostgreSQL이 가장 빠르다.**
- bounding box는 100만 건에서 오히려 MySQL이 근소 우위였지만, 우리 서비스 스코프에는 해당 사항 없음.
- MongoDB는 소~중규모에서 가장 빨랐지만 100만 건에서 역전되어 가장 느렸다 (인덱스는 정상 사용되고 있음을 `explain()`으로 확인했으나, 대량 결과 문서를 가져오는 fetch 비용이 두드러짐).

<br>

### 공간 인덱스 유무 비교 (100만 건, bounding box 1회)

| | 인덱스 없음 | 인덱스 적용 |
|---|---|---|
| PostgreSQL | 11,500ms | 1,806ms |
| MySQL | 19,600ms | 1,278ms |

인덱스 하나로 응답시간이 6~15배 차이 났다. "인덱스가 있어야 한다"는 사실 자체는 세 DB 공통이라 결정 근거로 쓰기 어렵지만, 아래 "인덱스 생성 비용"에서는 DB 간 차이가 크게 벌어졌다.

<br>

### 공간 인덱스 생성 시간 (100만 건)

| DB | 인덱스 | 생성 시간 |
|---|---|---|
| PostgreSQL | GIST (geography) | **12.2초** |
| MySQL | SPATIAL (POINT) | **4분 2초** |
| MongoDB | 2dsphere | 6.6초 |

MySQL은 PostgreSQL보다 인덱스 생성이 **약 20배** 느렸다. 공식 문서 기준으로 원인도 확인했다. MySQL은 일반 B-tree 인덱스에는 정렬 기반 고속 빌드(sorted index build)를 지원하지만, **공간(SPATIAL) 인덱스에는 이 최적화가 적용되지 않는다.**

> "Sorted index builds are not supported for spatial indexes."
> — [MySQL 8.0 Reference Manual: Sorted Index Builds](https://dev.mysql.com/doc/refman/8.0/en/sorted-index-builds.html)

매장이 계속 추가되는 서비스 특성상 인덱스 재생성/리빌드가 반복될 것을 감안하면, 이 차이는 운영 비용으로 계속 누적된다.

<br>

### 쿼리 작성 난이도 차이
- **PostgreSQL**: `ST_DWithin(geog, point, radius)` 한 줄로 인덱스 활용 + 정확한 거리 계산이 동시에 처리됨.
- **MySQL**: 거리 계산 함수(`ST_Distance_Sphere`)가 공간 인덱스를 전혀 지원하지 않아, `MBRContains`로 bounding box를 먼저 좁힌 뒤 정확한 거리로 재필터링하는 **2단계 쿼리**를 직접 구현해야 했다.

> "The optimizer ignores SPATIAL indexes on columns that have no SRID attribute... [지원되는 함수 목록]"
> — [MySQL 8.0 Reference Manual: SPATIAL Index Optimization](https://dev.mysql.com/doc/refman/8.0/en/spatial-index-optimization.html)

이 우회 로직은 지금 당장은 동작하지만, 앞으로 계속 유지보수해야 하는 복잡도로 남는다.

<br>

### PostgreSQL이 정확하고, MySQL이 가벼운 이유 (공식 근거)

> "Calculations on geographies (areas, distances, lengths, intersections, etc) must be calculated on the sphere, using more complicated mathematics."
> — [PostGIS: Introduction — Geography](http://postgis.net/workshops/postgis-intro/geography.html)

PostgreSQL의 `geography` 타입은 지구 곡률을 반영한 정밀 계산을 하는 반면, MySQL의 공간 함수는 평면 좌표 비교에 가깝다. 도시 내 반경 검색 정도 거리에서는 정확도 차이가 실질적으로 무의미하지만, **계산 비용 차이**는 데이터가 많아질수록 누적된다.

<br>

## 정합성 실험 (참고) — MySQL + MongoDB 이중 쓰기
---

DB 선택과는 별개로, "MySQL(원본) + MongoDB(조회용)" 조합을 썼을 때 정합성이 얼마나 깨지기 쉬운지도 간단히 확인했다.

| 케이스 | MySQL | MongoDB | 실패 감지 시간 |
|---|---|---|---|
| 정상 등록 | ✅ | ✅ | - |
| MongoDB 저장 직전 강제 예외 | ✅ | ❌ | 수 ms |
| MongoDB 컨테이너 다운 | ✅ | ❌ | 30초 (드라이버 기본 타임아웃) |

두 DB를 나눠 쓰면 이중 쓰기 실패, 재동기화 큐, 타임아웃 튜닝 같은 **추가 구현·운영 비용**이 생긴다는 것을 실측으로 확인했다. 단일 DB(PostgreSQL)로 충분하다면 이 복잡도 자체를 피할 수 있다.

<br>

## 검토한 대안
---

| DB | 장점 | 단점 |
|---|---|---|
| PostgreSQL (PostGIS) | radius 검색 전 구간 최고 성능, 쿼리 1줄로 단순, 인덱스 생성 20배 빠름, GEO 함수 생태계 성숙 | bounding box는 대용량에서 MySQL 대비 근소 열세 |
| MySQL | 팀에게 가장 익숙함, bbox 대용량에서 근소 우위 | 공간 인덱스 활용을 위한 쿼리 우회 로직 필요, 인덱스 생성 압도적으로 느림 |
| MongoDB | 소~중규모에서 가장 빠름, 스키마 유연 | 대용량(100만 건)에서 가장 느림, 이중 쓰기 시 정합성 관리 비용 추가 |

<br>

## 최종 결론 — PostgreSQL 선택
---

> 우리 서비스가 실제로 필요한 건 반경(radius) 검색뿐이다. 이 쿼리 기준으로 PostgreSQL이 모든 데이터 규모에서 가장 빠르고, 쿼리도 가장 단순하며, 인덱스 생성·재생성 비용도 가장 낮다. bounding box(지도 화면 연동 검색)는 현재 로드맵에 없고, 설령 나중에 필요해져도 그때 가서 MySQL의 근소한 우위를 재검토하면 된다.
>
> 정확도(지구 곡률 반영)와 계산 비용(평면 근사)이라는 두 DB의 근본적인 철학 차이가, 데이터 규모가 커질수록 실측 결과로 드러났다. 이걸 공식 문서 근거와 함께 담당 코치에게도 설명할 수 있었다. 또한 [PostgreSQL의 커뮤니티](https://stackoverflow.com/questions/tagged/postgresql) 크기가 방대하기에, 문제가 발생했을 때 해결 방안을 서치할 수 있다는 이점이 있었다.

<br>

## 적용 결과
---

### 관찰한 사실
- 최초 측정 시 PostgreSQL·MySQL 모두 인덱스를 만들었음에도 쿼리가 인덱스를 타지 않는 문제를 발견했다.
  - PostgreSQL: 원시 `latitude`/`longitude` 컬럼으로 즉석 계산하면 GIST 인덱스를 안 타고, 인덱스가 걸린 `geography` 컬럼을 **직접** 참조해야 함
  - MySQL: `ST_Contains`가 아니라 **`MBRContains`**를 써야 옵티마이저가 공간 인덱스를 선택함
  - MongoDB: 레거시 좌표쌍용 `$box`가 아니라 GeoJSON `$geometry`로 질의해야 `2dsphere` 인덱스를 씀
- 위 쿼리들을 인덱스 친화적으로 수정한 뒤 재측정해 위 결과표를 확정했다.
- 실제 서비스 저장소(`gachi-gacha`)에도 이 실험 결론을 반영해 H2 → PostgreSQL(PostGIS) 전환을 진행했다 (Flyway 마이그레이션으로 `geometry(Point,4326)` 컬럼과 GIST 인덱스 도입).

<br>

### 적용 전후
| 구분 | 적용 전 | 적용 후 |
|---|---|---|
| DB 선택 근거 | "커뮤니티가 크다" 등 정성적 판단 | 100/1만/100만 건 규모별 실측 데이터 |
| 반경 검색 성능 | 미검증 | PostgreSQL이 전 구간 최고 성능임을 확인 |
| 인덱스 검증 | "만들면 된다"는 가정 | `EXPLAIN`으로 실제 인덱스 사용 여부 직접 확인하는 습관 정착 |
| 이중 DB 정합성 리스크 | 미검증 | 실패 시나리오 재현 후 단일 DB로 회피 가능함을 확인 |

<br>

### 배운 점
- "인덱스를 만들었다"와 "쿼리가 그 인덱스를 탄다"는 별개다. `EXPLAIN`으로 직접 확인하지 않으면 인덱스가 있어도 없는 것처럼 느려질 수 있다.
- DB마다 "정확하지만 무거움" vs "가볍지만 근사적임" 같은 설계 철학 차이가 있고, 이건 벤치마크 수치뿐 아니라 공식 문서 근거로도 뒷받침할 수 있어야 다른 사람을 설득하기 쉽다.
- 성능 차이가 크지 않은 소규모 구간만 보고 판단하면 잘못된 결론에 이를 수 있다 (100건만 봤다면 MongoDB가 제일 빨라 보였을 것). 서비스가 실제로 도달할 규모까지 늘려서 봐야 한다.
- 정합성(이중 쓰기) 문제는 "일어날 수도 있다"가 아니라 실제로 재현해보면 구체적인 비용(타임아웃, 재동기화 로직)으로 드러난다.

<br>

### 더 학습해야 할 점
- 이번 실험은 Read(SELECT) 중심이었다. Write(INSERT) 처리량 자체의 DB별 차이는 별도로 측정하지 않았다.
- 실험 데이터는 8개 상권에 밀집된 합성 데이터라 실제 매장 분포보다 훨씬 조밀하다. 절대 수치보다 DB 간 상대 비교에 의미를 뒀는데, 실제 데이터가 쌓이면 재검증이 필요하다.
- bounding box(지도 화면 연동 검색)가 실제로 로드맵에 들어오면, 그 시점에 MySQL의 근소 우위를 다시 검토해야 한다.

<br>

### 질문
- PostgreSQL의 `geography` 타입 대신 `geometry` + SRID 4326으로 저장하고 쿼리 시점에 `::geography`로 캐스팅하는 방식(실서비스에 적용한 방식)이, 처음부터 `geography` 컬럼으로 저장하는 방식과 비교했을 때 성능·운영 측면에서 유의미한 차이가 있는지?