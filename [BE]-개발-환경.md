## 사전 요구사항
| 도구 | 버전 |
| --- | --- |
| Git | - |
| JDK | 21 (LTS) |
 
> Gradle은 프로젝트에 포함된 Gradle Wrapper를 사용하므로 별도 설치가 필요하지 않습니다.
 
## 시작하기
### 1. 저장소 클론
```bash
git clone https://github.com/woowacourse-teams/2026-gachi-gacha.git
cd 2026-gachi-gacha/backend
```
 
> 이 레포는 프론트엔드와 백엔드를 함께 관리하는 모노레포입니다. 백엔드 작업자는 원칙적으로 `backend/` 디렉터리 안에서만 작업합니다.
 
### 2. 빌드 및 실행
```bash
./gradlew build
./gradlew bootRun
```