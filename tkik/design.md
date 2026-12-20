# AI Thinking Archive (TKIK001)

> 실제 화면은 gate 뒤에서 운영합니다. key 요청 방법은 [프로필 첫 화면](../README.md)에 있습니다.

## 무엇을 왜

AI와 이야기하며 정리한 생각을 Markdown으로 모아 두는 개인 아카이브입니다. 혼자 쓰지만 몇 개는 골라 로그인 없이 읽을 수 있게 열어 둡니다.

## 구조

```mermaid
flowchart LR
  B["브라우저"] --> N["nginx<br/>허용 IP, 요청 제한"]
  N --> FE["Next.js<br/>화면, Markdown 렌더링"]
  FE --> API["Spring Boot<br/>API, 권한 판단"]
  API --> MD["Markdown 파일 (원본)"]
  API --> GIT["Git (변경 이력)"]
  API --> DB[("MySQL (검색 색인)")]
```

문서 원본은 Markdown 파일이고, DB의 색인은 언제든 원본에서 다시 만들 수 있습니다.

## 결정한 것

| 정한 것 | 버린 것 | 이유 |
|---|---|---|
| 혼자 쓰는 MVP | 팀이 함께 쓰는 서비스 | 범위를 줄여 먼저 끝냄 |
| 로그인은 GitHub 계정, 쓸 수 있는 사람은 한 명 | 회원 가입 | 혼자 쓰는 서비스 |
| 앱이 AI에 내용을 보내지 않음. AI가 정리한 md를 불러오기만 | 앱 안의 자동 AI | — |
| 비공개 문서가 목록·검색·Tag·상세로 새지 않는지 test로 확인 | — | 일부만 공개하는 구조라 새는 길을 막는 것이 핵심 |

## 지금 상태

- 2026-12-03 개인 Linux 서버에 처음 올렸습니다. 처음 정한 완료 기준(문서 20건 이상, 비공개 노출 0건, 검색이 잘 찾는지)을 써 보며 확인하는 중입니다.

`Java 25` `Spring Boot 4.2` `Next.js` `TypeScript` `MySQL 8.4` `Flyway` `nginx` `Docker`
