# Sun & Moon

유통 분야 Back-End를 오래 맡아 왔고, 지금은 Java를 중심으로 시스템을 설계부터 운영까지 하고 있습니다.
AI Agent와 함께 개발하면서, 사람이 정할 것과 AI에게 맡길 것을 나누고 그 결정을 기록으로 남기는 규칙을 만들고 있습니다.

아래 프로젝트는 그 규칙으로 만든 것들이고, 일부는 개인 Linux 서버에서 운영하고 있습니다.
운영 중인 서비스는 https://sunmoonwork.duckdns.org/ 에서 볼 수 있습니다.
초대 전용이라, 보고 싶으시면 key를 요청해 주세요.

## 대표 프로젝트

### [AI-Native-Development-Rules](https://github.com/schware/AI-Native-Development-Rules)
AI Agent와 일하다 보면 답이 그럴듯해서 그냥 넘어가게 되고, 왜 그렇게 정했는지는 채팅 속에 묻힙니다.
그래서 누가 무엇을 정했는지 기록으로 남기는 규칙을 만들고 있습니다. 아래 프로젝트들은 이 규칙을 적용해 만들었습니다.
결정은 결정 기록(DEC 문서)으로 남기고, 버전은 tag(v0.1.0 ~ v0.8.0)로 관리합니다.

### [aidev-KEDP001](https://github.com/schware/aidev-KEDP001)
한국은행, 통계청 같은 곳의 공식 통계를 모아서 보여 주는 서비스입니다. 이 규칙을 처음부터 끝까지 적용해 본 프로젝트입니다.
배포도 직접 운영해 보려고, 개발 서버에서 빌드하는 방법과 GitHub Actions로 빌드하는 방법을 함께 두었습니다.
Claude Code로 개발했고, Claude Code 설정은 저장소의 .claude 폴더에 두었습니다.
`Go` `Rust` `gRPC` `TypeScript` `PostgreSQL` `Docker` `GitHub Actions` `GHCR`

### [aidev-TKIK001](https://github.com/schware/aidev-TKIK001)
AI와 이야기하며 정리한 생각을 Markdown으로 모아 두는 개인 아카이브입니다. Obsidian 같은 도구를 직접 만들어 보고 싶었습니다.
혼자 쓰지만 일부 글은 로그인 없이 읽을 수 있게 열어 두었고, Linux 서버에 올려 운영하고 있습니다.
Claude Code로 개발했고, 지켜야 할 규칙은 저장소의 CLAUDE.md에 두었습니다.
`Java 25` `Spring Boot 4` `Next.js` `TypeScript` `MySQL` `nginx` `Docker`

### [sun-moon-java-platform](https://github.com/schware/sun-moon-java-platform)
매장에서 주문이 들어와 주방을 거쳐 매출로 남기까지, 그 흐름 전체를 직접 설계하고 만든 프로젝트입니다.
서비스를 여섯 개로 나누고, 매장 단말과는 Netty 서버로 연결했습니다. 지금은 새 서버로 옮기는 중입니다.
`Java 21` `Spring Boot` `Netty` `PostgreSQL` `Redis` `React` `TypeScript` `Electron` `Docker`



## 기술

- **Backend**: Java, Spring Boot, Netty, Go, REST, WebSocket, gRPC
- **Data**: PostgreSQL (JSONB, postgres_fdw), MySQL, Redis
- **Frontend · Client**: React, Next.js, TypeScript, Electron
- **Infra Ops**: Docker, Debian, nginx, GitHub Actions, GHCR
