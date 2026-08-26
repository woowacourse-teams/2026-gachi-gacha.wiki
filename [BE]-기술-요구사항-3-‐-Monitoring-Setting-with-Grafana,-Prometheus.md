# 개요 (Introduction)
   ## 모니터링 시스템 구축 목적 (애플리케이션 성능 및 인프라 상태 실시간 관측)
   원활한 서비스 제공과 트래픽, 자원의 관리를 위해서 시각화된 통계자료를 확인하기 위해서 구축합니다. 
특히 운영 환경에서 발생할 수 있는 잠재적 병목 구간을 사전에 파악하고, 시스템 장애 시 빠르게 원인을 분석하기 위한 **관측 가능성(Observability)** 을 확보하는 것이 주된 목적입니다.
   ## 주요 사용 기술 스택 (Prometheus, Grafana, Micrometer 등)
   - **Spring Boot Actuator & Micrometer**: 애플리케이션 내부 메트릭(JVM, HTTP 요청, 커넥션 풀 등) 수집
   - **Prometheus**: 시계열 데이터베이스(TSDB) 기반 메트릭 수집 및 저장
   - **Grafana**: 수집된 메트릭 데이터를 직관적인 대시보드 그래프로 시각화
# 아키텍처 및 연동 구조 (Architecture)
   ## 메트릭 수집 및 시각화 흐름도 (Spring Boot Actuator -> Prometheus -> Grafana)
```mermaid
graph TD
    subgraph Backend_Server ["백엔드 서버 (EC2)"]
        direction TB
        App["Spring Boot 애플리케이션<br>(Host 로컬 구동)"]
        Actuator["Spring Boot Actuator<br>(/actuator/prometheus 포트 노출)"]
        
        subgraph Docker_Containers ["Docker 컨테이너들"]
            NodeExp["Node-exporter<br>(시스템 메트릭)"]
            PGExp["Postgres-exporter<br>(DB 메트릭)"]
        end
        
        App -->|"메트릭 제공"| Actuator
    end

    subgraph Monitoring_Server ["모니터링 서버 (EC2)"]
        direction TB
        Prometheus["Prometheus<br>(메트릭 수집 및 저장 - TSDB)"]
        Grafana["Grafana<br>(대시보드 시각화)"]
        
        Prometheus -->|"Data Source 연동"| Grafana
    end

    %% 메트릭 수집 (Pull 방식)
    Prometheus -- "Spring Actuator 메트릭 수집" --> Actuator
    Prometheus -- "Node-exporter 메트릭 수집" --> NodeExp
    Prometheus -- "Postgres-exporter 메트릭 수집" --> PGExp

```
   ## 각 구성 요소의 역할 요약      
모니터링 시스템을 구성하는 각 요소들이 어떤 역할을 담당하고 데이터를 어떻게 주고받는지 정리한 내용입니다.

- **Spring Boot Actuator (백엔드 서버)**
  - 애플리케이션 내부의 상태(JVM 메모리, 힙(Heap) 사용량, HTTP 요청 처리 시간, 트래픽 등)를 측정할 수 있는 다양한 메트릭 데이터를 생성하고 외부에 엔드포인트(` /actuator/prometheus `)로 노출합니다.

- **Node-exporter (백엔드 서버 - Docker)**
  - 백엔드 EC2 서버 자체의 하드웨어 및 운영체제 레벨 자원 사용량(CPU, 메모리, Disk I/O, 네트워크 트래픽 등)을 수집하여 프로메테우스에 전달합니다.

- **Postgres-exporter (백엔드 서버 - Docker)**
  - 백엔드에서 사용 중인 PostgreSQL 데이터베이스의 상태, 쿼리 성능, 커넥션 풀 현황 등의 데이터베이스 메트릭을 수집합니다.

- **Prometheus (모니터링 서버)**
  - 설정된 수집 주기에 따라 백엔드 서버의 Actuator 및 익스포터들에 주기적으로 접근하여 메트릭 데이터를 긁어오는 **Pull 방식**으로 데이터를 수집합니다.
  - 수집한 모든 시계열 데이터를 자체적인 시계열 데이터베이스(TSDB)에 안전하게 저장합니다.

- **Grafana (모니터링 서버)**
  - Prometheus를 데이터 소스(Data Source)로 연결하여, 저장된 메트릭 데이터를 사용자가 한눈에 보기 쉽도록 시각적인 그래프와 대시보드로 렌더링합니다.
# 상세 설정 및 구현 방법 (Implementation Setup)
   - 3.1. Spring Boot 메트릭 수집 설정 (Micrometer 및 Actuator 의존성 추가)
   - 3.2. Prometheus 설정 (`prometheus.yml` 타겟 설정 및 도커 컴포즈 연동)
   - 3.3. Grafana 연동 및 대시보드 구성 (Data Source 연결 및 패널 템플릿 세팅)

# 주요 모니터링 지표 (Key Metrics & Dashboards)
   ## 시스템 리소스 지표 (CPU, 메모리, Disk I/O 등)
   ## 애플리케이션 핵심 지표 (JVM 메모리/GC, HTTP 요청 처리 시간, TPS, 에러율 등)

# 알람 설정 (Alerting - Optional)
   ## 장애 발생 시 슬랙(Slack) 또는 이메일 알림 연동 방법 (Alertmanager 활용 시)

# 트러블슈팅 및 개선 경험 (Troubleshooting & Learnings)
   ## 구축 과정에서 겪었던 주요 이슈와 해결 과정
   ## 모니터링을 통한 성능 분석 또는 인사이트 도출 사례