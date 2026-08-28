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
   ## 3.1. Spring Boot 메트릭 수집 설정 (Micrometer 및 Actuator 의존성 추가)
백엔드 서버(호스트 로컬 구동)에서 Prometheus로 애플리케이션 내부 메트릭을 전달하기 위해 **Spring Boot Actuator**와 **Micrometer Prometheus Registry** 의존성을 추가하고 설정을 구성했습니다.

### `application.yml` 설정
서버의 헬스 체크, 기본 정보뿐만 아니라 프로메테우스 스크래핑을 위한 엔드포인트를 노출하고, HTTP 요청 및 S3 클라이언트 요청에 대한 P95/P99 지연 시간 분포(Histogram)를 수집하도록 설정했습니다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, metrics
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true # HTTP API 요청 P95/P99 활성화
```
   ## 3.2. Prometheus 설정 (`prometheus.yml` 타겟 설정 및 도커 컴포즈 연동)
모니터링 서버(EC2)에서 **Docker Compose**를 활용해 `Prometheus`와 `Grafana` 컨테이너를 함께 띄우고, 백엔드 서버(10.0.0.184)의 Actuator 및 익스포터(Exporter)들로부터 메트릭을 수집하도록 설정했습니다.

### 1. `prometheus.yml` 설정
15초 주기로 백엔드 서버의 스프링 부트 Actuator, Node-exporter, Postgres-exporter에 접근하여 메트릭을 수집(Pull)하도록 타겟을 지정했습니다.

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  # 1. Spring Boot Actuator 모니터링
  - job_name: 'spring-boot'
    metrics_path: '/api/v1/actuator/prometheus'
    static_configs:
      - targets: ['10.0.0.184:80']

  # 2. 백엔드 EC2 OS 리소스 모니터링
  - job_name: 'backend-node'
    metrics_path: '/metrics/node'
    static_configs:
      - targets: ['10.0.0.184:80']

  # 3. PostgreSQL 모니터링
  - job_name: 'postgres'
    metrics_path: '/metrics/postgres'
    static_configs:
      - targets: ['10.0.0.184:80']
```
### 2. `docker-compose.yml` 설정  
모니터링 서버에서 Prometheus와 Grafana를 컨테이너로 동시에 구동하기 위한 구성입니다. 볼륨 설정을 통해 메트릭 데이터와 그라파나 설정이 재시작 시에도 유실되지 않도록 유지(Persistence)했습니다.
```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: always
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: always
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=your-secure-password # 보안을 위한 안전한 비밀번호로 변경 필수
    volumes:
      - grafana_data:/var/lib/grafana

volumes:
  prometheus_data:
  grafana_data:
```
### 3. 설정 핵심 포인트
**타겟 집중화**: 백엔드 서버 내부의 서비스들이 특정 포트나 경로를 통해 메트릭을 노출하고, 모니터링 서버의 프로메테우스가 이를 일원화하여 수집하도록 타겟(10.0.0.184:80)을 설정했습니다.

**데이터 영속성 확보**: Docker Volume(prometheus_data, grafana_data)을 구성하여 컨테이너가 재시작되어도 수집한 시계열 데이터와 그라파나 대시보드 세팅이 안전하게 보존되도록 했습니다.

## 3.3. Grafana 연동 및 대시보드 구성 (Data Source 연결 및 패널 템플릿 세팅)
<img width="1505" height="659" alt="image" src="https://github.com/user-attachments/assets/06d80a31-377b-4b1e-8902-14e5b23b7897" />
모니터링 서버의 Grafana 컨테이너에 접속하여, Prometheus를 데이터 소스(Data Source)로 등록하고 시스템 및 애플리케이션 상태를 직관적으로 확인할 수 있도록 대시보드를 구성했습니다.

### 1. Prometheus 데이터 소스 연동
- **접속 주소**: Grafana 웹 UI(`http://<모니터링-서버-IP>`) 접속 및 초기 로그인
- **Data Source 추가**: 
  - 유형을 **Prometheus**로 선택
  - Connection URL에 프로메테우스 컨테이너 주소(`http://localhost:8080` 또는 내부 네트워크 주소) 입력 후 연결 확인 (`Save & test`) 완료

### 2. 대시보드 및 패널 구성 내역
수집된 시계열 데이터를 바탕으로 인프라, 애플리케이션, 그리고 데이터베이스의 상태를 실시간으로 관측하기 위해 아래 항목들을 패널로 구성했습니다.
- **System Metrics (Node-exporter)**: 
  - 백엔드 EC2 서버의 Saturation CPU 사용률 및 부하 상태
- **Application Metrics (Spring Boot Actuator)**:
  - JVM 힙(Heap) 메모리 사용률 추이 (Eden, Old, Survivor 영역별 관측)
  - HTTP API 요청 처리량(TPS) 및 에러율(5xx 에러 수 및 에러율 %)
  - 응답 지연 시간 (Latency 평균, P95 Latency 및 주요 API 경로별 Latency 평균)
- **Database Metrics (PostgreSQL / Postgres-exporter)**:
  - 데이터베이스 활성 커넥션 수 (`gacha_db` 등 데이터베이스별 백엔드 세션 현황)
  - DB 상태 확인 (`pg_up`) 및 트랜잭션 커밋/롤백 추이

# 주요 모니터링 지표 (Key Metrics & Dashboards)
실제 운영 환경에서 서비스의 건강 상태와 병목 구간을 빠르게 파악하기 위해 구축한 주요 대시보드 지표입니다.

## 시스템 리소스 지표 (CPU, 메모리 등)
- **Saturation CPU 사용률**: 백엔드 EC2 인스턴스의 전반적인 CPU 부하를 실시간으로 추적하여 인프라 용량 한계 도달 여부 파악
- **Heap 메모리 사용률**: G1 Collector 영역(Eden, Old, Survivor)별 JVM 메모리 점유율을 모니터링하여 메모리 누수(Memory Leak) 사전 감지

## 애플리케이션 핵심 지표 (TPS, Latency, 에러율 등)
- **HTTP 요청 처리량 (TPS)**: 초당 처리되는 API 요청 건수를 측정하여 트래픽 추이 파악
- **응답 지연 시간 (Latency)**: 전체 평균 지연 시간뿐만 아니라 **P95 Latency** 및 `/stores`, `/stores/nearby`, `/stores/{storeId}/gachas` 등 주요 API 엔드포인트별 Latency 평균을 분리하여 사용자 체감 성능 관측
- **에러율**: 초당 5xx 서버 에러 발생 건수 및 전체 요청 대비 에러 비율(%)을 실시간 모니터링하여 장애 조기 감지
- **Database Metrics**: `gacha_db`의 활성 커넥션 수와 트랜잭션 커밋/롤백 추이를 통해 DB 병목 및 커넥션 고갈 여부 확인

# 트러블슈팅 및 개선 경험 (Troubleshooting & Learnings)
   ## 구축 과정에서 겪었던 주요 이슈와 해결 과정
- **EC2 인바운드 규칙 제한 및 프록시 설정 문제**
  - **문제 상황**: 백엔드 EC2 인스턴스의 보안 그룹(인바운드 규칙)을 유연하게 수정하기 어려운 제약이 있어, 모든 외부/내부 요청을 특정 포트(80, 8080)를 통해서만 처리해야 하는 상황이 발생했습니다.
  - **해결 과정**: Nginx를 리버스 프록시로 활용하여, 모니터링 서버의 Prometheus 및 익스포터 요청이 백엔드의 표준 포트와 정해진 경로(`.metrics_path`)를 통해 안전하게 우회 및 프록시 패스(Proxy Pass)될 수 있도록 구조를 맞추었습니다. 이를 통해 방화벽 규칙을 추가로 열지 않고도 원활하게 메트릭 수집 경로를 확보했습니다.
- **데이터베이스 익스포터 연동 및 세션 식별**
  - **문제 상황**: PostgreSQL 및 PostGIS 기반의 `postgres-exporter` 메트릭을 수집할 때, 기본 상태에서는 불필요한 시스템 DB(`template0`, `template1` 등)까지 함께 노출되어 대시보드가 복잡해지는 문제가 있었습니다.
  - **해결 과정**: 프로메테우스 타겟 및 그라파나 패널 쿼리 단계에서 `datname="gacha_db"`와 같이 실제 서비스 데이터베이스 명을 조건절로 명시하여, 운영에 핵심적인 활성 커넥션 수와 트랜잭션 추이를 정확히 필터링하여 관측할 수 있도록 개선했습니다.

- **DB 분리에 따른 모니터링 Expoter 분리 문제**
  - **문제 상황**: Docker Container를 사용하여 하나의 EC2에서 DB와 백서버가 같이 돌고있었고, 자원 사용 효율을 위해서 분리가 필요했습니다.
  - **해결 과정**: DB를 새로운 EC2로 이전하고, 기존 EC2에 같이 동작중이던 Node Expoter와 DB Expoter를 이전한 DB EC2로 가져와서 백서버의 Node Expoter + DB서버의 Node Expoter, DB Expoter로 변경하여 새롭게 연결을 했습니다.