# sun-moon — 매장 주문·주방·매출 시스템

> 실제 화면은 gate 뒤에서 운영합니다. key 요청 방법은 [프로필 첫 화면](../README.md)에 있습니다.

## 무엇을 왜

손님이 QR로 주문하면 POS, 주방 화면(KDS), 호출 화면(DID)을 거쳐 매출로 남기까지의 흐름 전체를 직접 설계하고 만든 프로젝트입니다. 매장 안에는 서버를 두지 않았습니다.

## 구조

```mermaid
flowchart LR
  QR["손님 QR 주문 웹"] --> CO["channel-order"]
  CO --> APP["APP-SERVER<br/>손님 원장·결제"]
  APP --> OMS["OMS<br/>주문·영업일·수령번호"]
  OMS -- 주문 이벤트 --> R[("Redis")]
  R --> DS["Device Server"]
  DS --> OMS
  POS["POS"] <-- WebSocket --> DS
  KDS["KDS 주방"] <-- WebSocket --> DS
  DID["DID 호출"] <-- WebSocket --> DS
  ADM["관리자"] --> BO["BO<br/>기준정보·관제"]
  BO --> DS
  OMS --- PG[("PostgreSQL")]
  APP --- PG
  BO --- PG
```

### 주문 한 건

```mermaid
sequenceDiagram
  participant C as 손님 QR 웹
  participant A as APP-SERVER
  participant O as OMS
  participant D as Device Server
  participant P as POS
  participant K as KDS
  participant S as DID
  C->>A: 주문 (channel-order 거쳐)
  A->>A: 손님 원장 기록, 결제 승인
  A->>O: 주문 생성 (PLACED)
  O-->>D: 주문 이벤트
  D-->>P: 새 주문
  P->>P: 거래번호 만들기
  P->>O: 수락 (ACCEPTED)
  P->>D: 매출 올리기
  D-->>K: 조리할 주문
  K->>O: 모든 줄 조리 완료 (PRODUCED)
  O-->>D: 상태 이벤트
  D-->>S: 호출 번호 표시
  K->>O: 수령 확인 (COMPLETED)
```

상태마다 주인이 하나입니다. 수락은 POS, 조리는 KDS, 수령은 메인 KDS가 하고, 서버도 그 역할을 확인합니다.

## 결정한 것

설계 결정 중 화면과 맞닿은 것입니다.

| 정한 것 | 버린 것 | 이유 |
|---|---|---|
| 매장 서버 없이, 모든 단말이 중앙 Device Server 하나에 붙음 | POS에 DB를 설치 (사실상 점서버) | 여러 단말이 함께 쓰는 DB를 매장에 두면 그것이 점서버가 됨. 요즘 방향은 점서버 없는 쪽 |
| 거래번호는 POS가 만듦. 다시 보내도 안전하게 unique 제약 | OMS가 채번 | 영수증의 매출 key(영업일자, 매장, POS, 거래번호)는 POS 기준 |
| 영업일은 OMS에 두고 사람이 개점·마감 | 자정이나 정한 시각에 타이머로 닫기 | 자정을 넘겨 장사하는 매장의 저녁이 두 날로 갈라짐 |
| 테이블은 번호가 아니라 위치를 가진 배송지 | 테이블 세션 (도착 때 열고 결제 때 닫음) | "그 메뉴를 그 자리로 가져다 준다"는 방향. 테이블 QR과 주문(영수증) QR을 나눔 |
| 품절은 판매일자에 걸기 | 메뉴에 품절 표시를 두고 마감 때 지우기 | 아무도 안 지우면 다음 날까지 남는 실패를 되돌릴 방법이 없음 |
| BO는 단말 상태를 복사하지 않고 원본에서 읽기만 | BO에 복사본 | 복사본은 언젠가 원본과 달라지고, 그날 어느 쪽이 맞는지 말할 수 없음 |

## 동작 장면

### POS
![POS](images/20-pos.png)

- **하는 일:** 영업 상태와 마감, QR 주문 수락 대기, 오늘 주문(수령번호, 거래번호), 오늘의 메뉴.
- **뒤에서:** Device Server와 WebSocket으로 새 주문을 받습니다. 수락하면 거래번호를 만들고 OMS에 알린 뒤 매출을 올립니다. 메뉴는 읽기 전용이고, BO에서 건 품절이 바로 비칩니다.

### KDS (주방)
![KDS 주방 화면](images/30-kds.png)

- **하는 일:** 조리 대기 → 조리 중 → 수령 대기 → 최근 완료.
- **뒤에서:** 조리는 주문의 줄 단위로 시작·완료하고, 모든 줄이 끝나면 주문이 조리 완료가 됩니다. 메인/보조 KDS 역할은 BO가 정하고, 메인이 3분 넘게 끊기면 다른 KDS가 비상 수령을 할 수 있으며 그 사실이 기록으로 남습니다.

### DID (호출 화면)
![DID 호출 화면](images/40-did.png)

- **하는 일:** 조리 중 번호와 조리 완료 번호.
- **뒤에서:** 조리 완료가 되면 Device Server가 같은 매장의 DID에 번호를 보냅니다. KDS와 DID는 매장 단위로 함께 움직여 따로 짝을 맞추지 않습니다.

### BO · 매출 조회
![BO 매출 조회](images/51-bo-sales.png)

- **하는 일:** 기간·매장별 주문, 수락, 거절, 미응답 건수와 매출액.
- **뒤에서:** POS가 올린 거래를 Device Server가 매출 표로 나눠 둡니다. 영업일자 기준이라 자정을 넘긴 주문도 그날 매출이고, 금액은 수락된 주문만 셉니다.

### BO · 메뉴
![BO 메뉴](images/52-bo-menu.png)

- **하는 일:** 메뉴 목록, 오늘의 가격, 가격 이력.
- **뒤에서:** 가격은 덮어쓰지 않고 이력으로 쌓고, 조회 일자에 맞는 가격을 씁니다. 기준정보 화면은 화면마다 코드를 새로 쓰지 않고 공통 정의로 만듭니다.

### BO · 매장 배치도
![BO 매장 배치도](images/53-bo-tables.png)

- **하는 일:** 층마다 칸을 눌러 그 자리에 테이블을 만듭니다.
- **뒤에서:** 테이블은 QR 주문이 가져다 줄 자리로 쓰입니다.

### BO · 장비
![BO 장비](images/54-bo-devices.png)

- **하는 일:** POS, KDS, DID를 매장별로 등록하고 KDS의 메인/보조 역할을 정합니다.
- **뒤에서:** 단말이 붙을 때 Device Server가 이 목록에 (매장, 장비, 종류)가 있는지 확인합니다.

### BO · POS Live Check
![POS Live Check](images/55-bo-pos-live.png)

- **하는 일:** POS마다 연결, 프로그램, 영업, 장비, 데이터 다섯 가지를 따로 봅니다.
- **뒤에서:** WebSocket 연결만으로 정상 영업이라고 보지 않습니다. 15초마다 다시 묻고, 보고가 끊기면 "모름"으로 보입니다. 전체 상태는 다섯 가지 중 가장 나쁜 값이라 마감한 밤에는 "중단"이 맞습니다.

## 지금 상태

- 2026-12-20 gate 뒤에 붙었습니다. 지금 운영 범위는 QR 주문 웹, POS·KDS·DID 웹 화면, BO입니다.
- 매장 단말용 Electron 셸은 지금 운영 범위 밖입니다.
- 처음에는 공유 Jetty와 Netty로 만든 BO가 있었고, 서비스마다 Docker container, BO는 Spring으로 다시 만들었습니다. 그 전 세대 저장소는 보관(archive)했습니다.

## 기술 선택 이유

- **Netty (Device Server):** 소켓, REST, WebSocket을 한 런타임에서 받습니다.
- **PostgreSQL (JSONB, postgres_fdw):** OMS와 APP-SERVER가 BO 기준정보를 읽기 전용 view로 읽습니다.
- **Redis:** OMS의 주문 이벤트를 Device Server로 전달합니다.
- **Docker:** 공유 Jetty 배포를 서비스마다 container로 바꿨습니다.
- **BO React 콘솔:** BO jar 안에 함께 실어 한 번에 배포합니다.

`Java 21` `Spring Boot` `Netty` `PostgreSQL` `Redis` `React` `TypeScript` `Docker`
