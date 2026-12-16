# Sun & Moon

유통 Back-End 를 오래 맡아 왔고, 지금은 Java 중심으로 시스템을 설계부터 운영을 하고 있습니다. 
AI Agent와 함께 개발하되, 사람이 결정할 것과 AI에게 맡길 것을 나누고 그 결정을 기록으로 남기는 규칙을 만들고 있습니다. 

아래 프로젝트는 그 규칙으로 만들고 실제로 운영 중인 것들입니다. 
운영 중인 서비스는 https://sunmoonwork.duckdns.org/ 에서 볼 수 있습니다. 
초대 전용으로 열어 두고 있어, 보고 싶으시면 key를 요청해 주세요.

## 대표 프로젝트

### [AI-Native-Development-Rules](https://github.com/schware/AI-Native-Development-Rules)
AI Agent와 일하다 보면 답이 그럴듯해서 그냥 넘어가게 되고, 왜 그렇게 정했는지는 채팅 속에 묻혀 버립니다.
그래서 누가 무엇을 정했는지 기록으로 남기는 규칙을 만들고 있습니다.

### [sun-moon-java-platform](https://github.com/schware/sun-moon-java-platform)
매장에서 주문이 들어와 주방을 거쳐 매출로 남기까지, 그 흐름 전체를 직접 설계하고 만들어 본 프로젝트입니다.
서비스를 여섯 개로 나누고, 매장 단말과는 Netty 서버로 붙였습니다.
`Java 21` `Spring Boot` `Netty` `PostgreSQL` `Redis` `React` `TypeScript` `Electron` `Docker`

### [aidev-KEDP001](https://github.com/schware/aidev-KEDP001)
한국은행, 통계청 같은 곳의 공식 통계를 모아서 보여 주는 서비스입니다. 이 규칙을 처음 끝까지 적용해 본 프로젝트입니다.
배포도 직접 운영해 보고 싶어서, 개발 서버에서 빌드하는 방법과 GitHub Actions로 빌드하는 방법을 함께 두었습니다.
`Go` `Rust` `gRPC` `TypeScript` `PostgreSQL` `Docker` `GitHub Actions` `GHCR`

### [aidev-TKIK001](https://github.com/schware/aidev-TKIK001)
AI와 이야기하며 정리한 생각을 Markdown으로 모아 두는 개인 아카이브입니다. Obsidian 같은 걸 직접 만들어 보고 싶었습니다.
혼자 쓰지만 몇 개는 골라서 로그인 없이 읽을 수 있게 열어 두었고, Linux Server 올려서 동작 시키고 있습니다.
`Java 25` `Spring Boot 4` `Next.js` `TypeScript` `MySQL` `nginx` `Docker`

## 기술

- **Backend**: Java, Spring Boot, Netty, Go, REST, WebSocket, gRPC
- **Data**: PostgreSQL (JSONB, postgres_fdw), MySQL, Redis
- **Frontend · Client**: React, Next.js, TypeScript, Electron
- **운영**: Docker, Debian, nginx, GitHub Actions, GHCR
