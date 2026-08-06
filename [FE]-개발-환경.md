## 사전 요구사항
| 도구 | 버전 |
| --- | --- |
| Node | 24.19.0 (LTS) |
| Git | - |
 
## 세팅 순서
1. 저장소 구조와 Node 버전 고정
2. `.editorconfig`, `.gitattributes`, `.gitignore`, README 구성
3. React·TypeScript 최소 실행 환경 구성
4. Webpack 개발 빌드 구성
5. Webpack 운영 빌드 구성
6. TypeScript strict 모드 적용
7. Prettier 적용
8. ESLint 적용
9. API 개발 프록시 설정
10. CI 구성

> 이 레포는 프론트엔드와 백엔드를 함께 관리하는 모노레포입니다. 프론트엔드 작업자는 원칙적으로 `frontend/` 디렉터리 안에서 작업합니다.

> 구체적인 설치·실행 명령어는 `frontend/package.json`의 스크립트를 참고해 주세요.