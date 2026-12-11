# Disclosure

> 건국대학교 2026학년도 2학기 졸업프로젝트 I (3177-003)

## 프로젝트 소개

DART에 공개된 국내 상장기업의 공시를 수집·구조화하고, 요약·질의응답·공시 간 비교를 제공하는 서비스입니다.

사업보고서, 분기보고서 같은 공시는 분량이 많고 표가 복잡해 필요한 정보를 찾기 어렵습니다. 이 서비스는 공시 원문을 검색 가능한 형태로 저장한 뒤, 사용자가 자연어로 질문하면 관련 공시를 찾아 답합니다. 모든 답변과 요약에는 공시명, 공시일, 접수번호, 원문 위치, DART 링크를 근거로 붙이고, 원문에서 확인한 사실과 LLM의 해석을 구분합니다.

## 주요 기능

**공시 수집·적재**

- DART OpenAPI로 신규 공시를 주기적으로 조회하고, 아직 적재하지 않은 공시를 자동으로 적재합니다.
- 공시 원문 XML을 목차 섹션과 표로 파싱하고, 검색 단위(청크)로 나눠 임베딩한 뒤 DB에 저장합니다.
- 공시 안의 표는 셀 단위로 구조화하고, 연결·별도 재무제표를 구분합니다.

**기업분석 보고서 (공시 요약)**

- 공시를 적재할 때 개요, 재무, 매출, 사업, 위험, 경영진, 주주 섹션별로 요약 보고서를 생성합니다.
- 요약에 쓴 근거 문장의 숫자가 원문에 실제로 있는지 검증합니다.

**공시 기반 질의응답**

- 질문에서 회사, 기간, 공시 종류를 인식해 해당 공시 안에서만 검색합니다.
- 임베딩 검색과 BM25 키워드 검색을 합친 하이브리드 검색으로 근거를 찾고, 검색된 표는 원본 표 전체로 확장합니다.
- 두 회사나 두 기간을 비교하는 질문은 공시마다 따로 검색해 함께 답합니다.
- 답변 문장마다 근거 번호를 붙이고, 근거에 답이 없으면 추측하지 않고 확인할 수 없다고 답합니다.
- 이전 대화 맥락을 이어받아 "그럼 영업이익은?" 같은 후속 질문에 답합니다.

**기업·공시 조회 화면**

- 저장된 기업 목록, 기업별 공시 목록, 공시별 요약 보고서를 볼 수 있습니다.

## Demo

**공시 Q&A**: 질문에 답하고, 답변의 근거 번호마다 공시명·공시일·접수번호·원문 위치·DART 링크를 보여줍니다.

![공시 Q&A](docs/images/qa.png)

**기업분석 보고서**: 공시를 적재할 때 섹션별 요약을 만들고, 원문에서 확인한 사실과 AI 해석, 근거 문장을 구분해 보여줍니다.

![기업분석 보고서](docs/images/report.png)

**기업 목록 / 기업별 공시 목록**

![기업 목록](docs/images/companies.png)

![기업별 공시 목록](docs/images/filings.png)

## 참여 팀원

- LeeJaeJunn
- donghun
- Yewon Kwon

## 개발 기간

2026.09.04 ~ 2026.11.25

## 기술 스택

| 구분       | 기술                                   |
| ---------- | -------------------------------------- |
| 백엔드     | Python 3.14, FastAPI, LangChain, uv    |
| LLM·임베딩 | OpenAI (Responses API, text embedding) |
| DB         | PostgreSQL 18, pgvector                |
| 프론트엔드 | React 19, TypeScript, Vite, pnpm       |
| 데이터     | DART OpenAPI                           |

## 실행 방법

### 사전 준비

- Python 3.14, [uv](https://docs.astral.sh/uv/)
- Node.js, [pnpm](https://pnpm.io/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (DB 실행용)
- OpenAI API 키, DART OpenAPI 키

### 데이터베이스

PostgreSQL 18 + pgvector를 Docker로 실행합니다. 프로젝트 루트에서 실행하세요.

```bash
docker compose up -d     # DB 실행
docker compose ps        # STATUS가 (healthy)이면 준비 완료
```

처음 한 번은 pgvector 확장을 켜고, BM25 키워드 검색 컬럼을 추가합니다.

```bash
docker compose exec db psql -U disclosure -d disclosure -c "CREATE EXTENSION IF NOT EXISTS vector;"
docker compose exec -T db psql -U disclosure -d disclosure < backend/sql/bm25.sql
```

| 항목                       | 값           |
| -------------------------- | ------------ |
| Host                       | `localhost`  |
| Port                       | `5433`       |
| Database / User / Password | `disclosure` |

- 중지: `docker compose down` (데이터는 유지)
- 데이터까지 초기화: `docker compose down -v`
- 로그 확인: `docker compose logs db`

### 백엔드

```bash
cd backend
uv sync
cp .env.example .env    # API 키 입력
uv run fastapi dev
```

http://localhost:8000 에서 실행되며, API 문서는 `/docs`에서 볼 수 있습니다.

### 공시 적재

`backend/`에서 실행합니다. 공시 1건을 DART 원문에서 받아 파싱·청킹·임베딩한 뒤 DB에 저장하고, 기업분석 보고서를 생성합니다.

```bash
uv run python -m src.ingest <접수번호> --corp-code <기업 고유번호>
```

보고서 생성에는 공시 1건당 약 1분이 걸립니다. 적재만 하려면 `--no-summary`를 붙입니다. 자세한 내용은 [docs/ingest.md](docs/ingest.md)를 참고하세요.

### DART 공시 스케줄러

`backend/`에서 실행합니다.

```bash
# 기본 조건으로 한 번 Dry Run
uv run python -m src.ingest.scheduler

# Dry Run 반복 실행
uv run python -m src.ingest.scheduler --interval 60

# 미적재 공시 최대 한 건 실제 적재
uv run python -m src.ingest.scheduler --ingest --limit 1
```

| 옵션          | 설명                                                | 기본값                                       |
| ------------- | --------------------------------------------------- | -------------------------------------------- |
| `--corp-code` | 지정한 기업 한 곳만 조회 (DART 기업 고유번호 8자리) | 삼성전자(`00126380`), SK하이닉스(`00164779`) |
| `--bgn-de`    | 조회 시작일 (`YYYYMMDD`)                            | KST 오늘의 6일 전                            |
| `--end-de`    | 조회 종료일 (`YYYYMMDD`)                            | KST 오늘                                     |
| `--pblntf-ty` | DART 공시 유형 (`A`~`J`)                            | `A` (사업·반기·분기보고서 및 해당 정정공시)  |
| `--interval`  | 실행 종료 후 다음 실행까지 대기 시간(초)            | 1회 실행                                     |
| `--ingest`    | 실제 적재 실행                                      | Dry Run                                      |
| `--limit`     | `--ingest` 사용 시 한 주기당 최대 적재 시도 건수    | 제한 없음                                    |

### 프론트엔드

```bash
cd frontend
pnpm install
pnpm dev
```

터미널에 표시되는 주소로 접속하세요. `/api/*` 요청은 백엔드(8000번 포트)로 전달되므로 백엔드를 함께 실행해야 합니다.

## 디렉터리 구조

```
Disclosure/
├── backend/              # FastAPI
│   ├── sql/              # 추가 스키마 SQL (BM25 검색 컬럼)
│   └── src/
│       ├── api/routes/   # 엔드포인트
│       ├── dart/         # DART OpenAPI 호출
│       ├── parsing/      # 공시 원문 XML 파싱
│       ├── chunking/     # 청크 분할
│       ├── embedding/    # 청크 임베딩
│       ├── ingest/       # 공시 적재, 스케줄러
│       ├── summary/      # 기업분석 보고서 생성
│       ├── qa/           # 질의응답
│       ├── filing/       # 기업·공시 목록 조회
│       ├── llm/          # LLM·임베딩 모델 생성
│       └── db/           # DB 연결
├── frontend/             # React + Vite
└── docs/                 # 설계·적재·질의응답 문서
```

## 문서

- [서비스 설계](docs/design.md)
- [공시 파싱·청킹·임베딩·적재](docs/ingest.md)
- [질의응답](docs/qa.md)
