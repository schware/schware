# 통관 서류 AI 파이프라인 (customs-doc-api)

> 개인 포트폴리오이고, 특정 회사의 공식 프로젝트가 아닙니다. 샘플은 모두 가짜 서류이고, HS 정답은 관세사 확인 전입니다.
> 시연 화면은 gate 뒤에서 운영합니다. key 요청 방법은 [프로필 첫 화면](../README.md)에 있습니다.

## 무엇을 왜

통관 서류(Invoice) PDF에서 필드를 뽑고(Claude), 금액을 검사하고, 품목마다 HS 코드 후보를 embedding 검색으로 좁힙니다. 같은 일을 API 직접 호출과 LangChain 두 방식으로 돌려 과정과 결과를 나란히 비교합니다.

## 구조

```mermaid
flowchart LR
  subgraph REC["기록 (내부망 관리자)"]
    PDF["가짜 Invoice PDF"] --> T["① 글자 추출"]
    T -->|글자 없음| V["①-b 쪽 이미지 → Claude vision"]
    T --> X["② Claude 필드 추출"]
    V --> X
    X --> C["③ 금액 검사 규칙 5개"]
    C --> H["④ HS 후보: embedding + pgvector"]
    H --> R[("run 기록")]
  end
  subgraph DEMO["시연 (gate 뒤)"]
    R --> API["replay API"]
    API --> UI["시연 화면"]
  end
```

새 run은 내부망 관리자 화면에서만 만듭니다. 시연은 닫힌 run 기록만 읽고 AI·DB·API key를 쓰지 않습니다.

## 결정한 것

| 정한 것 | 버린 것 | 이유 |
|---|---|---|
| 필드 추출은 한 번만 부르고, 금액 검사가 실패하면 바로 사람 검토 | 실패 내용을 붙여 한 번 더 요청 | 다시 부르면 검사를 통과하려고 숫자를 맞출 수 있어 서류의 원래 오류가 숨음 |
| 스캔 PDF는 Claude vision으로 읽음 | OCR 빼기 / OCR 엔진 추가 | 스캔 서류를 처리하지 못함 / 설치와 한국어 정확도 확인이 일정에 맞지 않음 |
| embedding은 각 회사 SDK 직접 호출 먼저, LangChain 판은 따로 돌려 비교 | embedding에 LangChain만 | 호출과 token·비용 기록이 라이브러리 안에 숨음 |
| 벡터는 모델마다 기본 차원, 인덱스 없는 정확한 검색 | 차원 통일 / HNSW 인덱스 | 줄이면 모델 성능이 바뀌어 비교에 변수가 생김 / 근사라 가까운 후보를 가끔 놓침 |
| 시연은 run 파일만 읽고 저장된 결과로 다시 계산 | 시연에도 DB를 두고 다시 검색 | 공개 시연 쪽에 DB와 API key를 두지 않아도 됨 |

## 동작 장면

### run 요약 (화면 1 · 직접 호출)
![run 요약](images/01-runs.png)

- **하는 일:** 저장된 run 하나의 조건(LLM, embedding, HS 문장 종류, 데이터 버전)과 점수를 봅니다.
- **뒤에서:** tolerance, top-k, HS 기준을 바꾸면 저장된 결과로 다시 계산합니다 (AI 호출 없음). 점수는 서로 다른 품목 19개 기준, 판정은 top-10 기준입니다.

### 필드 추출
![필드 추출](images/02-extract.png)

- **하는 일:** ① 글자 추출과 ② Claude가 뽑은 필드·품목 줄을 정답과 비교합니다.
- **뒤에서:** 정해 둔 모양으로 받아 schema가 검사합니다. 프롬프트는 "적힌 값 그대로, 계산·반올림·고치기 금지, 없으면 비움"입니다. 호출마다 token과 비용을 기록하고 하루 금액 상한을 지킵니다.

### 금액 검사
![금액 검사](images/03-check.png)

- **하는 일:** 필수값, 음수, 줄 금액, 소계, 합계 규칙 5개를 늘 같은 다섯 줄로 보여 줍니다.
- **뒤에서:** 하나라도 걸리면 값을 고치지 않고 검토(needs_review)로 넘깁니다. 계산에 필요한 값이 비면 실패로 봅니다. 금액은 Decimal, 할인은 양수로 적고 계산할 때만 뺍니다.

### HS 코드 후보
![HS 코드 후보](images/04-hs.png)

- **하는 일:** 품목마다 HS 코드 후보를 유사도 순으로 보여 줍니다. 초록 줄이 정답입니다.
- **뒤에서:** 품목 설명을 embedding해 관세청 HS부호 10자리 11,327개와 cosine 유사도로 비교합니다. 1위 유사도가 기준보다 낮으면 검토로 넘기고, 기준은 모델마다 다릅니다.

### LangChain 판 (화면 2)
![LangChain 판](images/05-langchain.png)

- **하는 일:** 같은 일을 LangChain Retriever로 돌린 run을 봅니다.
- **뒤에서:** 동작 기록은 callback으로 run 파일에만 남기고 외부 추적 서비스로 보내지 않습니다.

### 비교
![직접 호출과 LangChain 비교](images/06-compare.png)

- **하는 일:** 같은 embedding 모델, 같은 서류로 돌린 직접 호출(왼쪽)과 LangChain(오른쪽)을 나란히 놓습니다.
- **뒤에서:** 처리 과정(호출 수, 한 번에 보낸 품목 수, token, 시간)을 먼저, 결과를 그 아래에 둡니다.

관리자 화면(run 만들기, 가짜 서류 한 건 올리기, 시연으로 복사)은 내부망에서만 열리고, 시연 쪽에서 관리자 주소는 항상 막힙니다. API key와 비용 화면이 있어 캡처하지 않았습니다.

## 지금 상태

- 가짜 서류 10장, 서로 다른 품목 19개로 실험 E1~E5와 LangChain 판을 돌렸습니다. HS 정답은 관세사 확인 전입니다.
- 2026-12-20 시연이 gate 뒤에 붙었습니다. 실제 서류로는 돌리지 않습니다.

## 기술 선택 이유

- **PostgreSQL + pgvector:** HS 데이터와 벡터를 한 DB에 두고 정확한 검색을 합니다.
- **asyncpg, pypdfium2:** 허용형 라이선스만 쓰는 규칙에 맞춰 골랐습니다 (psycopg, PyMuPDF를 쓰지 않음).
- **직접 호출 + LangChain:** 호출이 코드에 보이는 판과 라이브러리 판을 같은 조건으로 비교하려는 것입니다.

`Python` `FastAPI` `Claude API` `LangChain` `PostgreSQL` `pgvector` `OpenAI Embedding` `Voyage AI` `Gemini API` `Docker`
