| **구분** | **사용 기술** |
| --- | --- |
| **Language / Framework** | Java 21, Spring Boot |
| **Library** | JPA |
| **Database** | H2 (프로토타입 단계) |
| **Map / Tile** | Planetiler, tileserver-gl (OpenStreetMap 기반 타일 생성·서빙) |
| **Infra** | Docker |
| **Build Tool** | Gradle Wrapper |
| **CI/CD** | GitHub Actions |
| **Code Review** | CodeRabbit |

### 선정 이유
- **Java 21 LTS**: 안정적인 실행 환경과 최신 Java 기능 활용
- **Spring**: 웹 API와 비즈니스 로직을 일관된 구조로 개발
- **JPA**: 데이터 접근 로직과 도메인 로직 분리
- **Gradle Wrapper**: 별도의 Gradle 설치 없이 팀원과 CI가 동일한 버전으로 빌드
- **H2**: 초기 단계에서 외부 데이터베이스 구성 없이 빠르게 개발
- **Planetiler + tileserver-gl**: OpenStreetMap 원본 데이터를 직접 타일로 변환·서빙해, 지도 API 벤더 종속 없이 자체 지도 인프라 구성