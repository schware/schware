# Sun & Moon

**Backend Developer** — 서비스를 나누고, 이어 붙이고, 운영하는 시스템을 만듭니다.
설계 결정은 ADR 로 남기고, AI Agent 와 함께 개발하는 방식을 규칙으로 정리하고 있습니다.

## 대표 프로젝트

### [sun-moon-java-platform](https://github.com/schware/sun-moon-java-platform)
매장 주문·주방·매출 시스템. 손님 주문(QR·앱·키오스크)부터 POS·주방 화면·매출까지를
Spring Boot 서비스 6개, Netty Device Server, React 단말 화면, Electron 매장 셸로 나누어 만들었습니다.
설계 결정 15편을 ADR 로 남겼습니다.
`Java 21` `Spring Boot` `Netty` `PostgreSQL` `Redis` `React` `TypeScript` `Electron` `Docker`

### [AI-Native-Development-Rules](https://github.com/schware/AI-Native-Development-Rules)
AI Agent 와 함께 개발할 때, 사람의 요청·AI 의 제안·사람의 결정 사이에 경계를 세우는 규칙입니다.
결정을 채팅 속에 묻지 않고 기록으로 남기는 방법을 v0.5 까지 다듬었고, 진행 방식(Sun, Moon)과 함께 하나의 흐름(SunMoon)으로 정리했습니다.
아래 프로젝트에 적용하고 있습니다.

### [aidev-KEDP001](https://github.com/schware/aidev-KEDP001)
한국 경제 데이터 플랫폼. 한국은행 ECOS·KOSIS·공공데이터포털의 공식 통계를 수집해 보여 줍니다.
위 규칙을 적용해 만든 프로젝트입니다.
배포는 세 가지로 나누어 운영합니다. 개발 서버 build, GitHub Actions build + GHCR(최근 5개 보관), GitHub Actions build + artifact(14일 안에 확정).
어느 방식이든 PR 검사를 통과해 main에 merge된 commit만 배포합니다.
`Go` `Rust` `gRPC` `TypeScript` `PostgreSQL` `Docker` `GitHub Actions` `GHCR`

### [aidev-TKIK001](https://github.com/schware/aidev-TKIK001)
AI Thinking Archive. 생각이 발전하는 과정을 쓴 Markdown 문서를 혼자 보관하고, Tag로 연결하고, 고른 문서만 로그인 없이 공개하는 개인 아카이브입니다.
위 규칙으로 결정 35개를 기록하며 만들었습니다. GitHub OAuth 로그인, 공개·비공개 권한, MySQL full-text 검색, 집 서버에 nginx IP 허용 목록으로 배포했습니다.
`Java 25` `Spring Boot 4` `Next.js` `TypeScript` `MySQL` `nginx` `Docker`

## 기술

- **Backend**: Java 21, Spring Boot 3, Netty, Go, REST, WebSocket, gRPC
- **Data**: PostgreSQL (JSONB, postgres_fdw), Redis
- **Frontend · Client**: React, TypeScript, Electron
- **운영**: Docker, Debian, nginx, GitHub Actions, GHCR
