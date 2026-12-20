# KEDP — 한국 경제 데이터 플랫폼

> 운영 화면은 gate 뒤에 있습니다. key 요청 방법은 [프로필 첫 화면](../README.md)에 있습니다. 소스는 [aidev-KEDP001](https://github.com/schware/aidev-KEDP001)에 공개되어 있습니다.

## 무엇을 왜

한국은행 ECOS, 통계청 KOSIS, 공공데이터포털의 공식 통계를 하루 한 번 모아, 주요 경제지표 42개를 한 화면에서 봅니다.

## 구조

```mermaid
flowchart LR
  B["브라우저"] --> N["nginx<br/>화면 파일, API 전달"]
  N --> GO["Go<br/>조회·관리자 API, 하루 1회 수집"]
  GO -- gRPC --> RS["Rust<br/>응답 정리·검증·저장"]
  GO --> DB[("PostgreSQL")]
  RS --> DB
  GO -- HTTPS --> EXT["ECOS · KOSIS · 공공데이터포털"]
```

바깥에 열린 곳은 nginx 하나입니다. API key는 Go만 가지고, image에는 넣지 않습니다.

## 결정한 것

| 정한 것 | 버린 것 | 이유 |
|---|---|---|
| 외부 호출·웹 API는 Go, 응답 정리·검증은 Rust, 둘은 gRPC | TypeScript와 Go만 / Rust를 명령으로 실행, HTTP·JSON, DB로 주고받기 | .proto 약속으로 타입과 구조 변경을 관리 |
| 실제 API 응답을 먼저 모은 뒤 DB 설계 | — | 제공처마다 응답 모양이 달라, 본 뒤에 key와 단위를 정함 |
| MVP는 조회만 | 조회와 비교를 MVP에 | 수집 → 저장 → 조회를 먼저 끝냄. 비교와 AI는 2차 |
| 배포는 세 가지: 개발 서버 build를 기본, GitHub build + GHCR, GitHub build + artifact를 더함 | 하나만 유지 / package 비공개 + 읽기 token | 되돌리기와 QA 확정을 나눔. 비공개 package는 token 관리가 늘고 무료 한도를 넘으면 비용 |

## 동작 장면

### 주요 경제지표
![주요 경제지표 홈](images/01-home.png)

- **하는 일:** 구분별(성장·경기, 물가, 고용·소득 등 9개) 지표 카드. 최신값, 기준 시점, 직전 대비 증감.
- **뒤에서:** Go가 하루 한 번 세 제공처를 부르고, Rust가 제공처마다 다른 응답을 정리·검증해 저장합니다. 화면은 저장된 값만 읽습니다.

### 지표 상세
![지표 상세](images/02-indicator.png)

- **하는 일:** 추이 차트(기간 조절), 최근 데이터, 지표 정보(출처, 통계 코드, 주기, 마지막 수집 시각), 관련 지표.
- **뒤에서:** 공식기관이 이미 낸 값을 고치면 이전 값을 이력으로 남깁니다.

관리자 화면(지표 추가·노출·순서, 수집 시각과 제공처 상태, 하루 방문자 수)은 지정 주소, 허용 IP, 계정을 모두 맞아야 열립니다. API key는 화면에서 다루지 않고, 방문 통계에 IP를 저장하지 않습니다.

## 지금 상태

- MVP 완료 (2026-11-01). 지표 42개, 구분 9개, 제공처 3곳, 하루 1회 자동 수집.
- 소스는 public으로 두고 개발을 이어 갑니다.

## 기술 선택 이유

- **Go:** 외부 API 수집과 서비스 API를 단순하게 만듭니다.
- **Rust:** 제공처 응답의 정리와 검증을 안전하게 처리합니다.
- **gRPC:** Go와 Rust 사이 약속(.proto)을 관리하고 구조 변경을 추적합니다.
- **Docker:** 개발 환경과 실행 환경 차이를 줄입니다.

`Go` `Rust` `gRPC` `TypeScript` `React` `PostgreSQL` `Docker` `GitHub Actions` `GHCR`
