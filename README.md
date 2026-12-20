# Sun & Moon

유통 분야 Back-End를 오래 맡아 왔고, 지금은 Java를 중심으로 시스템을 설계부터 운영까지 하고 있습니다.
AI Agent와 함께 개발하면서, 사람이 정할 것과 AI에게 맡길 것을 나누고 그 결정을 기록으로 남기는 규칙을 만들고 있습니다.

아래 프로젝트는 그 규칙으로 만든 것들이고, 일부는 개인 Linux 서버에서 운영하고 있습니다.
운영 중인 서비스는 초대 전용이라, 보고 싶으시면 key를 요청해 주세요.(rosenritter@me.com)

소스는 aidev-KEDP001만 공개하고, 나머지는 비공개로 두었습니다. 대신 실제 운영 화면으로 소개합니다.

[운영 화면 (gate)](gate/images)

<p>
  <img src="gate/images/01-front.png" width="49%" alt="첫 화면">
  <img src="gate/images/02-key.png" width="49%" alt="key 입력 화면">
</p>

## 대표 프로젝트

### AI-Native-Development-Rules
AI Agent와 일하다 보면 답이 그럴듯해서 그냥 넘어가게 되고, 왜 그렇게 정했는지는 채팅 속에 묻힙니다.
그래서 누가 무엇을 정했는지 기록으로 남기는 규칙을 만들고 있습니다. 아래 프로젝트들은 이 규칙을 적용해 만들었습니다.
결정은 결정 기록(DEC 문서)으로 남기고, 버전은 tag(v0.1.0 ~ v0.8.0)로 관리합니다.

### [aidev-KEDP001](https://github.com/schware/aidev-KEDP001)
한국은행, 통계청 같은 곳의 공식 통계를 모아서 보여 주는 서비스입니다. 이 규칙을 처음부터 끝까지 적용해 본 프로젝트입니다.
배포도 직접 운영해 보려고, 개발 서버에서 빌드하는 방법과 GitHub Actions로 빌드하는 방법을 함께 두었습니다.
Claude Code로 개발했고, Claude Code 설정은 저장소의 .claude 폴더에 두었습니다.
`Go` `Rust` `gRPC` `TypeScript` `PostgreSQL` `Docker` `GitHub Actions` `GHCR`

<p>
  <img src="kedp/images/01-home.png" width="49%" alt="주요 경제지표 홈">
  <img src="kedp/images/02-indicator.png" width="49%" alt="지표 상세">
</p>

### [통관 서류 AI 파이프라인 (asap)](asap/images)
통관 서류(Invoice) PDF를 읽어 필드를 뽑고 금액을 검사한 뒤, HS 코드 후보를 찾아 주는 과정을 다시 보여 주는 시연입니다.
같은 일을 API를 직접 부르는 방식과 LangChain으로 만든 방식 두 가지로 돌려 결과를 나란히 비교합니다. 샘플은 모두 가짜 서류입니다.
`Python` `Claude API` `LangChain` `Voyage AI` `OpenAI Embedding`

<p>
  <img src="asap/images/01-runs.png" width="49%" alt="run 요약">
  <img src="asap/images/02-extract.png" width="49%" alt="필드 추출">
</p>
<p>
  <img src="asap/images/04-hs.png" width="49%" alt="금액 검사와 HS 코드 후보">
  <img src="asap/images/06-compare.png" width="49%" alt="직접 호출과 LangChain 비교">
</p>

### [Lucky Streak Box](lusb/images)
평일마다 영어 문장 하나. 단어 순서를 맞히고 출석하는 작은 습관을 매일 이어 가도록 돕습니다.
주말에는 그 주 문장을 횟수 제한 없이 다시 풀어 보는 복습 화면이 열립니다.
`Java`

<p>
  <img src="lusb/images/01-home.png" width="49%" alt="로그인 화면">
  <img src="lusb/images/04-review.png" width="49%" alt="주말 복습 화면">
</p>

### aidev-TKIK001
AI와 이야기하며 정리한 생각을 Markdown으로 모아 두는 개인 아카이브입니다. Obsidian 같은 도구를 직접 만들어 보고 싶었습니다.
혼자 쓰지만 일부 글은 로그인 없이 읽을 수 있게 열어 두었고, Linux 서버에 올려 운영하고 있습니다.
Claude Code로 개발했고, 지켜야 할 규칙은 저장소의 CLAUDE.md에 두었습니다.
`Java 25` `Spring Boot 4` `Next.js` `TypeScript` `MySQL` `nginx` `Docker`

### [sun-moon-java-platform](sun-moon/images)
매장에서 주문이 들어와 주방을 거쳐 매출로 남기까지, 그 흐름 전체를 직접 설계하고 만든 프로젝트입니다.
서비스를 여섯 개로 나누고, 매장 단말과는 Netty 서버로 연결했습니다. 지금은 새 서버로 옮기는 중입니다.
`Java 21` `Spring Boot` `Netty` `PostgreSQL` `Redis` `React` `TypeScript` `Electron` `Docker`

<p>
  <img src="sun-moon/images/20-pos.png" width="49%" alt="POS 단말">
  <img src="sun-moon/images/30-kds.png" width="49%" alt="KDS 주방 화면">
</p>
<p>
  <img src="sun-moon/images/51-bo-sales.png" width="49%" alt="BO 매출 조회">
  <img src="sun-moon/images/54-bo-devices.png" width="49%" alt="BO 장비">
</p>

## 기술

- **Backend**: Java, Spring Boot, Netty, Go, Python, REST, WebSocket, gRPC
- **Data**: PostgreSQL (JSONB, postgres_fdw), MySQL, Redis
- **Frontend · Client**: React, Next.js, TypeScript, Electron
- **AI**: Claude API, LangChain, Embedding (OpenAI, Voyage AI, Gemini API)
- **Infra Ops**: Docker, Debian, nginx, GitHub Actions, GHCR
