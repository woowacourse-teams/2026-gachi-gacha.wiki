PostgreSQL(PostGIS) · MySQL(Spatial) · MongoDB(2dsphere)를 각각
독립된 데이터소스로 연결한 Spring Boot 멀티 데이터소스 앱
→ 대전 중심 좌표 기준 반경 데이터 1,000건을 3개 DB에 동일 적재
→ /api/spatial/{postgres|mysql|mongo} 조회(GET)·삽입(POST) API
→ k6 시나리오: 조회 10 VU × 20초 실행 후, 삽입 5 VU × 20초 순차 실행
   (같은 DB 자원을 두 시나리오가 동시에 두들기지 않도록 분리)
```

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

### 결과 (더미데이터 1,000건 규모, ms)

| 구분 | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|
| 조회(Read) mean / p95 | 6.66 / 8.36 | 17.66 / 20.54 | 12.91 / 16.89 |
| 삽입(Write) mean / p95 | 6.06 / 8.66 | 7.15 / 9.95 | **1.73** / 2.75 |

- **조회는 PostgreSQL이 가장 빠르고 MySQL이 가장 느리다** — nGrinder 실험(100건/1만 건 규모)에서 관찰한 경향과 방향이 같다.
- **삽입은 MongoDB가 압도적으로 빠르다.** 단일 문서 저장 구조라 공간 인덱스 갱신 비용이 RDB의 GiST/SPATIAL 인덱스 갱신보다 가볍다는 이론과 일치한다.
- MySQL은 조회·삽입 양쪽에서 세 DB 중 가장 느렸다 — nGrinder 실험에서 "쿼리 우회 로직 필요, 인덱스 생성 20배 느림"으로 확인한 MySQL의 상대적 약점과 같은 방향의 결과.

### 유의사항

- 이 실험은 nGrinder 실험과 **별도의 Spring 앱, 별도의 더미데이터(1,000건 고정)**로 진행했다 — 100/1만/100만 건 규모 비교표와 수치를 직접 합산하지 않고 **보조 검증 자료**로만 취급한다.
- 스키마를 `hibernate.hbm2ddl.auto`로 자동 생성해, 인덱스가 실제로 쿼리에 사용되는지까지는 nGrinder 실험만큼 `EXPLAIN`으로 엄밀히 검증하지 않았다.
- 그럼에도 "PostgreSQL이 조회에서 안정적으로 빠르다"는 방향성은 서로 다른 도구·환경으로 진행한 두 실험(nGrinder, k6) 모두에서 일관되게 나타났고, k6 실험은 여기에 더해 **Write(INSERT) 비교**라는 nGrinder에서 다루지 않은 축까지 보여줬다는 점에서 최종 결론(PostgreSQL 선택)을 보강하는 근거로 참고했다.

## 📊 실험 결과
---

### 응답시간 (Mean / P95, ms) — 공간 인덱스 적용 후

| 규모 | 쿼리 | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|---|
| 100건 | bbox | 7.0 / 10.2 | 11.6 / 21.8 | 4.8 / 6.4 |
| 100건 | radius | 4.0 / 5.2 | 10.0 / 13.1 | 4.8 / 6.1 |
| 10,000건 | bbox | 12.7 / 14.7 | 12.6 / 11.2 | 7.1 / 9.3 |
| 10,000건 | radius | 7.4 / 11.5 | 14.0 / 19.0 | 7.0 / 11.8 |
| 1,000,000건 | bbox | 1,805.5 / 2,473.0 | 1,277.9 / 2,063.5 | 3,180.1 / 4,094.8 |
| 1,000,000건 | radius | **1,097.1** / 1,568.9 | 1,308.4 / **1,566.1** | 2,549.1 / 3,314.4 |

- 소~중규모(100건, 1만 건)에서는 세 DB 모두 큰 차이가 없다 (전부 수 ms~수십 ms 수준).
- 100만 건 규모에서 **radius(우리 서비스가 실제로 쓸 쿼리)는 전 구간에서 PostgreSQL이 가장 빠르다.**
- bbox는 100만 건에서 오히려 MySQL이 근소 우위였지만, 우리 서비스 스코프에는 해당 사항 없음.
- MongoDB는 소~중규모에서 가장 빨랐지만 100만 건에서 역전되어 가장 느렸다 (인덱스는 정상 사용되고 있음을 `explain()`으로 확인했으나, 대량 결과 문서를 가져오는 fetch 비용이 두드러짐).

### 공간 인덱스 유무 비교 (100만 건, bbox 1회)

| | 인덱스 없음 | 인덱스 적용 |
|---|---|---|
| PostgreSQL | 11,500ms | 1,806ms |
| MySQL | 19,600ms | 1,278ms |

인덱스 하나로 응답시간이 6~15배 차이 났다. "인덱스가 있어야 한다"는 사실 자체는 세 DB 공통이라 결정 근거로 쓰기 어렵지만, 아래 "인덱스 생성 비용"에서는 DB 간 차이가 크게 벌어졌다.

### 공간 인덱스 생성 시간 (100만 건)

| DB | 인덱스 | 생성 시간 |
|---|---|---|
| PostgreSQL | GIST (geography) | **12.2초** |
| MySQL | SPATIAL (POINT) | **4분 2초** |
| MongoDB | 2dsphere | 6.6초 |

MySQL은 PostgreSQL보다 인덱스 생성이 **약 20배** 느렸다. 공식 문서 기준으로 원인도 확인했다: MySQL은 일반 B-tree 인덱스에는 정렬 기반 고속 빌드(sorted index build)를 지원하지만, **공간(SPATIAL) 인덱스에는 이 최적화가 적용되지 않는다.**

> "Sorted index builds are not supported for spatial indexes."
> — [MySQL 8.0 Reference Manual: Sorted Index Builds](https://dev.mysql.com/doc/refman/8.0/en/sorted-index-builds.html)

매장이 계속 추가되는 서비스 특성상 인덱스 재생성/리빌드가 반복될 것을 감안하면, 이 차이는 운영 비용으로 계속 누적된다.

### 쿼리 작성 난이도 차이

- **PostgreSQL**: `ST_DWithin(geog, point, radius)` 한 줄로 인덱스 활용 + 정확한 거리 계산이 동시에 처리됨.
- **MySQL**: 거리 계산 함수(`ST_Distance_Sphere`)가 공간 인덱스를 전혀 지원하지 않아, `MBRContains`로 bounding box를 먼저 좁힌 뒤 정확한 거리로 재필터링하는 **2단계 쿼리**를 직접 구현해야 했다.

> "The optimizer ignores SPATIAL indexes on columns that have no SRID attribute... [지원되는 함수 목록]"
> — [MySQL 8.0 Reference Manual: SPATIAL Index Optimization](https://dev.mysql.com/doc/refman/8.0/en/spatial-index-optimization.html)

이 우회 로직은 지금 당장은 동작하지만, 앞으로 계속 유지보수해야 하는 복잡도로 남는다.

### PostgreSQL이 정확하고, MySQL이 가벼운 이유 (공식 근거)

> "Calculations on geographies (areas, distances, lengths, intersections, etc) must be calculated on the sphere, using more complicated mathematics."
> — [PostGIS: Introduction — Geography](http://postgis.net/workshops/postgis-intro/geography.html)

PostgreSQL의 `geography` 타입은 지구 곡률을 반영한 정밀 계산을 하는 반면, MySQL의 공간 함수는 평면 좌표 비교에 가깝다. 도시 내 반경 검색 정도 거리에서는 정확도 차이가 실질적으로 무의미하지만, **계산 비용 차이**는 데이터가 많아질수록 누적된다.

## 정합성 실험 (참고) — MySQL + MongoDB 이중 쓰기
---

DB 선택과는 별개로, "MySQL(원본) + MongoDB(조회용)" 조합을 썼을 때 정합성이 얼마나 깨지기 쉬운지도 간단히 확인했다.

| 케이스 | MySQL | MongoDB | 실패 감지 시간 |
|---|---|---|---|
| 정상 등록 | ✅ | ✅ | - |
| MongoDB 저장 직전 강제 예외 | ✅ | ❌ | 수 ms |
| MongoDB 컨테이너 다운 | ✅ | ❌ | 30초 (드라이버 기본 타임아웃) |

두 DB를 나눠 쓰면 이중 쓰기 실패, 재동기화 큐, 타임아웃 튜닝 같은 **추가 구현·운영 비용**이 생긴다는 것을 실측으로 확인했다. 단일 DB(PostgreSQL)로 충분하다면 이 복잡도 자체를 피할 수 있다.

## 검토한 대안
---

| DB | 장점 | 단점 |
|---|---|---|
| PostgreSQL (PostGIS) | radius 검색 전 구간 최고 성능, 쿼리 1줄로 단순, 인덱스 생성 20배 빠름, GEO 함수 생태계 성숙 | bbox는 대용량에서 MySQL 대비 근소 열세 |
| MySQL | 팀에게 가장 익숙함, bbox 대용량에서 근소 우위 | 공간 인덱스 활용을 위한 쿼리 우회 로직 필요, 인덱스 생성 압도적으로 느림 |
| MongoDB | 소~중규모에서 가장 빠름, 스키마 유연 | 대용량(100만 건)에서 가장 느림, 이중 쓰기 시 정합성 관리 비용 추가 |

## 최종 결론 — PostgreSQL 선택
---

> 우리 서비스가 실제로 필요한 건 반경(radius) 검색뿐이다. 이 쿼리 기준으로 PostgreSQL이 모든 데이터 규모에서 가장 빠르고, 쿼리도 가장 단순하며, 인덱스 생성·재생성 비용도 가장 낮다. bbox(지도 화면 연동 검색)는 현재 로드맵에 없고, 설령 나중에 필요해져도 그때 가서 MySQL의 근소한 우위를 재검토하면 된다.
>
> 정확도(지구 곡률 반영)와 계산 비용(평면 근사)이라는 두 DB의 근본적인 철학 차이가, 데이터 규모가 커질수록 실측 결과로 드러났다. 이걸 공식 문서 근거와 함께 팀 코치에게도 설명할 수 있었다.

## 적용 결과
---

### 관찰한 사실

- 최초 측정 시 PostgreSQL·MySQL 모두 인덱스를 만들었음에도 쿼리가 인덱스를 타지 않는 문제를 발견했다.
  - PostgreSQL: 원시 `latitude`/`longitude` 컬럼으로 즉석 계산하면 GIST 인덱스를 안 타고, 인덱스가 걸린 `geography` 컬럼을 **직접** 참조해야 함
  - MySQL: `ST_Contains`가 아니라 **`MBRContains`**를 써야 옵티마이저가 공간 인덱스를 선택함
  - MongoDB: 레거시 좌표쌍용 `$box`가 아니라 GeoJSON `$geometry`로 질의해야 `2dsphere` 인덱스를 씀
- 위 쿼리들을 인덱스 친화적으로 수정한 뒤 재측정해 위 결과표를 확정했다.
- 실제 서비스 저장소(`gachi-gacha`)에도 이 실험 결론을 반영해 H2 → PostgreSQL(PostGIS) 전환을 진행했다 (Flyway 마이그레이션으로 `geometry(Point,4326)` 컬럼과 GIST 인덱스 도입).

### 적용 전후

| 구분 | 적용 전 | 적용 후 |
|---|---|---|
| DB 선택 근거 | "커뮤니티가 크다" 등 정성적 판단 | 100/1만/100만 건 규모별 실측 데이터 |
| 반경 검색 성능 | 미검증 | PostgreSQL이 전 구간 최고 성능임을 확인 |
| 인덱스 검증 | "만들면 된다"는 가정 | `EXPLAIN`으로 실제 인덱스 사용 여부 직접 확인하는 습관 정착 |
| 이중 DB 정합성 리스크 | 미검증 | 실패 시나리오 재현 후 단일 DB로 회피 가능함을 확인 |

### 배운 점

- "인덱스를 만들었다"와 "쿼리가 그 인덱스를 탄다"는 별개다. `EXPLAIN`으로 직접 확인하지 않으면 인덱스가 있어도 없는 것처럼 느려질 수 있다.
- DB마다 "정확하지만 무거움" vs "가볍지만 근사적임" 같은 설계 철학 차이가 있고, 이건 벤치마크 수치뿐 아니라 공식 문서 근거로도 뒷받침할 수 있어야 다른 사람을 설득하기 쉽다.
- 성능 차이가 크지 않은 소규모 구간만 보고 판단하면 잘못된 결론에 이를 수 있다 (100건만 봤다면 MongoDB가 제일 빨라 보였을 것). 서비스가 실제로 도달할 규모까지 늘려서 봐야 한다.
- 정합성(이중 쓰기) 문제는 "일어날 수도 있다"가 아니라 실제로 재현해보면 구체적인 비용(타임아웃, 재동기화 로직)으로 드러난다.

### 더 학습해야 할 점

- 이번 실험은 Read(SELECT) 중심이었다. Write(INSERT) 처리량 자체의 DB별 차이는 별도로 측정하지 않았다.
- 실험 데이터는 8개 상권에 밀집된 합성 데이터라 실제 매장 분포보다 훨씬 조밀하다. 절대 수치보다 DB 간 상대 비교에 의미를 뒀는데, 실제 데이터가 쌓이면 재검증이 필요하다.
- bbox(지도 화면 연동 검색)가 실제로 로드맵에 들어오면, 그 시점에 MySQL의 근소 우위를 다시 검토해야 한다.

### 질문

- PostgreSQL의 `geography` 타입 대신 `geometry` + SRID 4326으로 저장하고 쿼리 시점에 `::geography`로 캐스팅하는 방식(실서비스에 적용한 방식)이, 처음부터 `geography` 컬럼으로 저장하는 방식과 비교했을 때 성능·운영 측면에서 유의미한 차이가 있는지?