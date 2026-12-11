# AGENTS.md

DART 공시 기반 질의응답 서비스. 국내 상장기업 공시를 수집·구조화하고, 요약·질의응답·기간별 비교를 제공한다.
서비스 목표, 기능, 데이터 구조 등 전체 설계는 [docs/design.md](docs/design.md)를 참고한다.

## 단계

Phase 4와 Company Knowledge(기업 지식 비교·누적·업데이트)는 추후 구현이므로 요청이 없으면 구현하지 않는다.
자세한 범위는 [docs/design.md](docs/design.md)의 `추후 구현` 섹션을 참고한다.

## 구조

```
Disclosure/
├── backend/            # FastAPI (Python 3.14, uv)
│   ├── pyproject.toml
│   ├── .env            # 비밀값. 커밋 금지 (.env.example 참고)
│   ├── sql/            # 덤프 이후 추가한 스키마 SQL (bm25.sql: BM25 키워드 검색 컬럼)
│   └── src/
│       ├── main.py     # FastAPI app (entrypoint: src.main:app)
│       ├── config.py   # pydantic-settings로 .env 로드
│       ├── api/
│       │   ├── main.py # 기능별 라우터를 api_router로 통합
│       │   └── routes/ # 기능별 엔드포인트 (root, chat, qa, companies, filings)
│       ├── db/         # 공통: DB 연결 풀 (session.py)
│       ├── llm/        # 공통: LLM·임베딩 모델 생성 (models.py)
│       ├── dart/       # DART OpenAPI 호출
│       ├── parsing/    # 공시 원문 XML 파싱
│       ├── chunking/   # 청크 분할
│       ├── embedding/  # 청크 임베딩
│       ├── ingest/     # 공시 1건 적재 (DART 원문 → 파싱·청킹·임베딩 → DB)
│       ├── qa/         # 질의응답 (질문 → 검색 → 답변)
│       ├── filing/     # 저장된 기업·공시 목록 조회
│       └── summary/    # 공시 요약(analysis) 생성·조회 (공시 적재 때 생성)
├── frontend/           # Vite + React 19 + TypeScript, pnpm
└── docs/
    ├── design.md       # 서비스 설계 문서
    ├── ingest.md       # 공시 파싱·청킹·임베딩·적재
    └── qa.md           # 질의응답
```

## DB 구조

PostgreSQL 18 + pgvector. 루트의 `docker-compose.yml`로 실행한다. (`localhost:5433`, DB·User·Password 모두 `disclosure`)
현재 스키마는 팀원이 공유한 덤프(`disclosure-*.dump`)로 복원한 것이며, 마이그레이션 코드는 아직 없다.
덤프 이후 추가한 스키마는 `backend/sql/`의 SQL 파일로 DB마다 한 번 실행한다 (명령어 참고).
모든 테이블은 `rcept_no`(접수번호)로 `filing`에 연결되고, 공시를 삭제하면 하위 데이터도 함께 삭제된다(`ON DELETE CASCADE`).

```
filing                        # 공시 메타데이터 (공시 1건 = 1행)
├── rcept_no         text         [필수] PK  접수번호
├── corp_code        text         [필수] DART 기업 고유번호
├── corp_name        text         [필수] 기업명
├── report_nm        text         [필수] 공시명 (예: 사업보고서 (2023.12))
├── report_type      text         [필수] 공시 유형 (예: 사업보고서)
├── period           text         [필수] 보고 기간 (예: 2023.12)
├── rcept_dt         text         [필수] 공시일 (YYYYMMDD)
├── is_latest        boolean      [필수] 같은 기간 공시 중 최신(정정 반영) 여부, 기본값 true
├── dart_url         text         [필수] DART 원문 링크
├── parser_version   text         [필수] 파서 버전 (예: p3)
├── chunker_version  text         [필수] 청크 분할 버전 (예: c3-cb144e)
└── loaded_at        timestamptz  [필수] 적재 시각, 기본값 now()

filing_table                  # 공시 안의 표를 구조화한 데이터
├── table_id         text         [필수] PK
├── rcept_no         text         [필수] FK → filing
├── section_id       text         [필수] 표가 속한 목차 섹션 ID
├── table_index      integer      [필수] 공시 안에서 표 순서
├── title            text         [선택] 표 제목 (예: 12. 차입금)
├── group_title      text         [선택] 상위 묶음 제목
├── xbrl_code        text         [선택] XBRL 코드 (예: {XBRL}NT_S_D822405)
├── unit_raw         text         [선택] 단위 원문 (예: 백만원)
├── as_of            text         [선택] 기준일
├── period_label     text         [선택] 당기 | 전기 등
├── basis            text         [필수] consolidated(연결) | separate(별도) | unknown
├── basis_source     text         [선택] basis 판단 근거 (xbrl | section_title | preceding_heading)
├── context_before   jsonb        [필수] 표 앞 문맥 문장 배열
├── notes            jsonb        [필수] 표 주석 배열
├── header           jsonb        [필수] 열 헤더 배열
└── cells            jsonb        [필수] 셀 2차원 배열 ({raw, row, column, type, unit})

chunk                         # RAG 검색 단위 (청크 + 임베딩)
├── chunk_id         text         [필수] PK
├── rcept_no         text         [필수] FK → filing
├── section_id       text         [필수] 목차 섹션 ID
├── section_path     text         [필수] 목차 경로 (예: III. 재무에 관한 사항 > 5. 재무제표 주석)
├── kind             text         [필수] section(섹션 전체) | text(본문) | table(표) | table_kv(표를 "항목=값"으로 편 것)
├── table_id         text         [선택] FK → filing_table (kind가 table, table_kv일 때)
├── text             text         [필수] 검색·임베딩용 텍스트 (앞에 [기업 | 공시 | 섹션] 문맥 포함)
├── raw              text         [필수] 원문 텍스트
├── meta             jsonb        [필수] 필터용 메타데이터 (corp_code, corp_name, report_nm, report_type,
│                                        period, year, rcept_dt, section_title, section_level, tags 등)
├── embedding        vector(1536) [선택] 임베딩. section은 전부, table은 대부분 비어 있음
└── bm25             tsvector     [자동] BM25 키워드 검색용 토큰 ('토큰':나온 위치). text, table_kv만 값이 있음
                                         DB가 text로부터 자동 계산한다 (generated column, backend/sql/bm25.sql).
                                         적재 코드는 이 컬럼을 넣지 않는다

analysis                      # LLM 기업분석 보고서 (공시 1건 × 템플릿 1개 = 1행)
├── rcept_no         text         [필수] PK, FK → filing
├── template         text         [필수] PK  분석 양식 (예: company_analysis)
├── title            text         [필수] 보고서 제목
├── version          text         [필수] 분석 로직·프롬프트 버전
├── model            text         [필수] 사용한 LLM 모델
├── parser_version   text         [필수] 사용한 파서 버전
├── chunker_version  text         [필수] 사용한 청크 분할 버전
├── usage            jsonb        [필수] {input_tokens, output_tokens, usd}
├── created_at       timestamptz  [필수] 생성 시각, 기본값 now()
└── sections         jsonb        [필수] 섹션 객체 배열
    └── [ ]                           # summary, overview, financials, sales, operations, risk, management, shareholders
        ├── id, kind, title, status   섹션 식별자, summary | section, 제목, 생성 상태
        ├── headline        string        한 줄 결론
        ├── overview        string        본문 요약 (원문에서 확인한 사실)
        ├── interpretation  string[]      LLM 해석
        ├── watch           string[]      지켜볼 항목
        ├── table_markdown  string        섹션 표 (없으면 "")
        ├── sources         object[]      근거 {rcept_no, source, section, period, quote, url, chunk_id, verified, problems, rcept_dt, report_nm}
        ├── check           object        근거 검증 요약 {n_evidence, n_unverified, table_unverified_numbers}
        └── diag            object        디버깅용 진단 정보
```

알려진 문제

- `analysis.sections[].sources[].chunk_id`가 `wiki:` 접두어를 갖고 있어 `chunk.chunk_id`와 바로 연결되지 않는다.
- `analysis.sections[].sources[]`의 `rcept_dt`, `report_nm`이 null이다. 공시 정보는 `filing`에서 조인해 쓴다.
- 기업 테이블이 없다. 기업명은 `filing`, `chunk.meta`에 문자열로 중복 저장되어 있다.

## 명령어

백엔드 (`backend/`에서 실행)

- 개발 서버: `uv run fastapi dev` → http://localhost:8000, API 문서는 `/docs`
- 패키지 추가: `uv add <package>` (`pip install` 사용 금지)
- 의존성 동기화: `uv sync`
- 공시 1건 적재 (DART 원문 → 파싱·청킹·임베딩 → DB → 기업분석 보고서 생성): `uv run python -m src.ingest <접수번호> --corp-code <기업 고유번호>` (자세한 내용은 [docs/ingest.md](docs/ingest.md))
  - 보고서(analysis) 생성은 LLM을 섹션마다 호출한다(공시 1건에 7~8회, 약 1분). 적재만 시험할 때는 `--no-summary`를 붙인다.

DB 스키마 추가 (저장소 루트에서, DB마다 한 번. 여러 번 실행해도 된다)

- BM25 키워드 검색 컬럼: `docker compose exec -T db psql -U disclosure -d disclosure < backend/sql/bm25.sql`
  - 실행하지 않으면 질의응답 검색이 `bm25` 컬럼이 없다는 오류로 실패한다.

프론트엔드 (`frontend/`에서 실행)

- 개발 서버: `pnpm dev`
- 빌드: `pnpm build`
- 린트: `pnpm lint` (ESLint)
- 패키지 추가: `pnpm add <package>` (npm, yarn 사용 금지)

## 규칙

- 백엔드 기능 코드는 `backend/src/` 아래 기능별 폴더에 작성한다. (예: `src/llm/`)
- 엔드포인트는 `src/api/routes/`에 기능별 파일로 작성하고, `src/api/main.py`에 `include_router`로 등록한다. `src/main.py`에 직접 추가하지 않는다.
- 환경 변수와 API 키는 `backend/.env`에 두고 `config.py`의 `Settings`를 통해서만 읽는다. 새 설정을 추가하면 `.env.example`도 함께 갱신한다.
- 요청과 응답 스키마는 Pydantic 모델로 정의한다.
- LLM·임베딩 호출은 `src/llm/models.py`의 `get_chat_model()`, `get_embeddings()`로 만든 LangChain 모델을 사용한다. 기능 코드에서 모델 객체를 직접 만들지 않는다.
  - 채팅 모델은 OpenAI Responses API(`use_responses_api=True`)를 사용한다.
  - 모델 이름은 코드에 하드코딩하지 않고 `settings.openai_model`, `settings.embedding_model`을 사용한다.
  - 프롬프트와 호출 로직은 각 기능 폴더(예: `src/qa/`)에 둔다. `src/llm/`에는 모델 생성만 둔다.
- 공시 데이터에서 나온 모든 답변과 요약에는 근거(공시명, 공시일, 접수번호, 원문 위치, DART 링크)를 연결한다. 원문에서 확인한 사실과 LLM의 해석은 구분한다.

## 커밋·브랜치

- 커밋 메시지: `타입: 변경 내용 요약` (요약은 한글로 짧게). 커밋 하나에는 관련된 변경만 담는다.
  - 타입: `feat` 새 기능 | `fix` 버그 수정 | `refactor` 동작 변경 없는 개선 | `docs` 문서 | `test` 테스트 | `chore` 설정·의존성 등
  - 예: `feat: DART 공시 목록 조회 추가`, `fix: 오래된 공시의 파일명 경로 제거`
- `.env`, API 키, `*.dump`는 커밋하지 않는다.
- `main`은 항상 실행되는 상태로 유지한다. `main`에 직접 커밋하지 않고 브랜치에서 작업한 뒤 `git merge --no-ff`로 합친다.
- 브랜치 이름: `작업자/작업내용` (작업자는 영문 이름이나 GitHub 아이디, 작업 내용은 영어 소문자와 `-`). 예: `jaejun/qa-retriever`
- 작업이 길어지면 중간에 `git pull origin main`으로 충돌을 미리 해결한다. merge 충돌을 해결하면 실행되는지 확인한 뒤 push한다.

## 기술 방향 (계획, 미확정)

- DB: PostgreSQL + pgvector (메타데이터, Company Knowledge, 벡터 검색을 한 DB에서 처리)
- 질의응답 파이프라인(Phase 3)과 Company Knowledge 업데이트 로직에 LangGraph 도입. Phase 1~2는 LangChain으로 구현한다.
- DART OpenAPI: `corpCode.xml`(기업 고유번호), `list.json`(공시 목록), `document.xml`(공시 원문)
