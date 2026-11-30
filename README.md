# 🌷 꽃피다 (Bloomy)

> 영어 유치원 대신, 집에서 피는 영어 — **만 4~7세 영어 자율 학습 AI 코칭 웹 서비스**

아이의 하루 학습량과 만족도·흥미·이해도를 부모가 1분 만에 기록하면, AI 코치가 매일
독려·보완·커리큘럼 조정까지 답해줍니다. 영어는 '증서'가 아니라 **영어로 사고하는 사람**을
키우는 여정이라는 철학이 모든 메시지에 스며 있습니다.

## 링크

| 항목 | 위치 |
|---|---|
| 🌐 배포 URL | https://codyssey-native-c03-final.vercel.app |
| 기획서 · 요구 명세서 | [`01-기획서.md`](01-기획서.md) · [`02-요구-명세서.md`](02-요구-명세서.md) |
| 시스템 아키텍처 | [`02-요구-명세서.md` §4](02-요구-명세서.md#4-시스템-아키텍처) |
| RAG 추천 자료 목록 (67개) | [`05-RAG-추천-자료.md`](05-RAG-추천-자료.md) |
| 사용자 피드백과 반영 (요약) | [`06-사용자-피드백-반영.md`](06-사용자-피드백-반영.md) |
| 사용자 테스트 기록 · 상세 판단 | [`docs/user-test.md`](docs/user-test.md) · [`docs/feedback-report.md`](docs/feedback-report.md) |
| 협업 기록 | [`docs/collaboration.md`](docs/collaboration.md) |
| 안정성·예외 처리 (반복 실행 27,000건) | [`docs/stability.md`](docs/stability.md) |
| 코드 컨벤션 (ruff) | [`docs/code-style.md`](docs/code-style.md) |
| 발표 자료 | [`00-슬라이드.pdf`](00-슬라이드.pdf) |
| 시연 영상 | (준비 중) |

## 팀원 및 역할

| 코드 | 이름 | 역할 | 주요 산출물 |
|------|------|------|-------------|
| B | 이종명 | PM / 백엔드 | 기획·명세 문서, `backend/`, 통합·배포 |
| A | 박상혁 | AI / 데이터 | `Bloomy-AI/` (RAG·코치 Agent·Memory) — PR #1 |
| F | 박진성 | 프론트엔드 / 콘텐츠 | `learning/` 아이 학습 화면·콘텐츠·에셋 |
| Q | 양정현 | QA / 사용자 테스트 / 문서 | 실사용자 테스트 운영, 피드백 수집·정리 — PR #2 |

### 저장소와 기여 증빙

- 저장소: https://github.com/harold-llm/codyssey-native-C03_final (공개) · 기본 브랜치 `main` = 배포 브랜치(push 시 Vercel 자동 배포)
- 브랜치 운영: 팀원 작업은 각자 브랜치(`feature/ai-offline`, `feature/bloomy-learning-integration`, `docs/q-user-feedback`)에서 진행해 `main`에 병합(PR #1·#2). 기획·백엔드·통합은 B가 `main`에서 진행

| 팀원 | GitHub | 담당 기능 | 기여 증빙 |
|---|---|---|---|
| B 이종명 | `harold-llm` | 기획·명세 문서, 백엔드 전체(인증·온보딩·분기 엔진·코치·리포트·자동화), 팀원 산출물 통합, 배포, 피드백 반영 | 백엔드 구현 [`4de41c2`](https://github.com/harold-llm/codyssey-native-C03_final/commit/4de41c2) · 통합 [`0e67598`](https://github.com/harold-llm/codyssey-native-C03_final/commit/0e67598) · [커밋 목록](https://github.com/harold-llm/codyssey-native-C03_final/commits/main?author=harold-llm) |
| A 박상혁 | `psh30427-ops` | RAG 추천 엔진, 코치 Agent, Long-term Memory, LLM 클라이언트, 단위 테스트 84개 | [PR #1 Add Bloomy AI modules](https://github.com/harold-llm/codyssey-native-C03_final/pull/1) · [`995f72a`](https://github.com/harold-llm/codyssey-native-C03_final/commit/995f72a) (`feature/ai-offline`) |
| F 박진성 | `parkjs497562-tech` | 아이 학습 화면, 학습 데이터·추천 로직, 이미지 에셋 20종 | [`1f83084`](https://github.com/harold-llm/codyssey-native-C03_final/commit/1f83084) (`feature/bloomy-learning-integration`) |
| Q 양정현 | `yjh88` | 실사용자 테스트 운영(보호자 6명), 피드백 수집·정리 문서 | [PR #2 실사용자 피드백 수집·정리](https://github.com/harold-llm/codyssey-native-C03_final/pull/2) · [`9d71607`](https://github.com/harold-llm/codyssey-native-C03_final/commit/9d71607) 외 2건 |

통합 경위(수동 통합과 원 커밋 연결), 커밋 수와 기여량의 관계는 [`docs/collaboration.md`](docs/collaboration.md)에 정리했습니다.

## 핵심 AI 활용

| 기술 요소 | 어디서 | 하는 일 |
|---|---|---|
| **RAG** | `Bloomy-AI/ai/rag/`, `backend/ai_bridge.py` | 아이 나이·단계·학습 시간·보유 교재로 카탈로그 67종을 검색(TF-IDF(Term Frequency 단어 빈도 · Inverse Document Frequency 역문서 빈도) + 메타데이터 필터) → Claude가 **검색된 자료 ID 안에서만** 4주 20일 계획을 고름. 구체적 후보가 충분하면 '앱 전체' 같은 묶음 항목은 제외 |
| **AI Agent** | `backend/coach.py`, `Bloomy-AI/ai/agent/` | 부모 기록 → 의도 분류 → 규칙 분기(C 수정 요청 → B 어려움 → A 잘함) → 도구(계획 반복·교체·진도)로 다음 카드 조정 → 코칭 메시지. 발달 진단·효과 보증 금지 가드레일 |
| **Long-term Memory** | `backend/coach.py` (`memory_facts`), `backend/curriculum.py` | 아이별 최근 14일 기록에서 연속 지표(연속 학습일, 이해도·흥미 저하 연속, 잘한 날 연속)를 뽑고 피드백마다 `memory_facts`에 기록, 권 진도는 이전 계획에서 이어감 → 코칭 분기·계획 조정·카드의 '기록 근거'에 사용. 기록 3일 미만이면 추세 판단 보류 |
| **자동화 워크플로우** | `backend/scheduler.py`, `vercel.json` | Vercel Cron이 매일 09:00 KST 아침 카드 알림 + 미기록 리마인드 |

- LLM: Claude(`claude-haiku-5-5`). 키가 없거나 호출이 실패하면 같은 규칙을 따르는 규칙 기반으로 동작합니다.
- AI가 쓴 메시지에는 "AI가 작성한 코칭 메시지입니다.", 규칙 기반으로 쓴 메시지에는 "규칙 기반으로 작성한 코칭 메시지입니다." 라벨이 붙고, 화면 배지도 구분됩니다.
- 서비스 원칙: 앱은 **외부 자료(책·영상·앱)를 무엇을, 어떻게, 몇 분, 무엇을 확인하며 할지 부모에게 안내**합니다. 앱 안에서 아이가 공부하게 만들지 않습니다(단어 그림·탭 음성 정도만).

## 사용자 테스트 결과

- 테스터: 배포 앱을 사용한 **보호자 6명**(만 4~5세 자녀, 모두 다른 가정). 그 밖에 익명 시트 응답 2건, 사용자 관점 검토 보고서 1건. 테스트 운영과 피드백 수집·정리는 Q 양정현.
- 주요 피드백 → 반영:
  - "단어를 누르면 소리가 났으면" (보호자 4명) → 단어·표현·글자 카드 탭 시 영어 음성
  - "아이와 볼 땐 한국어 뜻·발음 표기가 불필요" → 그림 + 영어만, 한국어 뜻은 부모용 토글
  - "알파벳을 모르는 아이는 ABC부터" → 진단 결과에 따라 첫 주 외부 알파벳 자료 우선
  - "추천 자료를 어떻게 쓰는지 모르겠다" → 카드에 자료 정체·찾는 법·공식 링크·비용·부모 역할
  - "활동이 더 구체적이면" → ORT·Songbirds 등 권·회차 단위 카드
  - 리포트 날짜 오류, 근거 없는 "좋은 흐름" 문구 → 수정
  - "단계에 맞는 영어 동요를 매일 추천해 주면" → 오늘의 동요(공식 채널 YouTube 링크 1곡)
  - "그날 테스트하고 작은 보상을" → 앱 안 퀴즈 대신 기록 후 "이렇게 칭찬해 주세요"(부모가 하는 칭찬 표현·방법)
- 반영하지 않은 것: 앱 안 퀴즈·애니메이션·아이 혼자 학습 — 앱이 학습 공간이 되어 서비스 본질이 바뀌기 때문(이유는 [`06-사용자-피드백-반영.md`](06-사용자-피드백-반영.md)).

## 추천 콘텐츠 카탈로그

RAG가 추천하는 자료 67개가 각각 무엇인지(책·앱·영상), 어디서 무엇을 찾는지, 권 단위 학습 순서는 [`05-RAG-추천-자료.md`](05-RAG-추천-자료.md)에 정리돼 있습니다. 이 문서는 `backend/data/catalog.json`·`content_guide.json`에서 **자동 생성**됩니다.

- 수동 생성: `python3 scripts/gen_catalog_doc.py`
- 자동 갱신: 저장소마다 한 번 `git config core.hooksPath .githooks` → 두 JSON을 바꾼 커밋에 문서가 함께 갱신돼 들어갑니다.
- smoke test가 문서가 오래됐는지 검사합니다.

## 빠르게 실행

**로컬 개발 (의존성 0, 표준 라이브러리만):**

```bash
python3 backend/main.py
# → http://127.0.0.1:8787  (SQLite 저장)
```

**로컬에서 Vercel과 동일한 구성으로 (FastAPI + Postgres):**

```bash
python3 -m venv .venv && ./.venv/bin/pip install -r requirements.txt uvicorn
DATABASE_URL='postgresql://...' ./.venv/bin/python -m uvicorn api.index:app --port 8000
```

스모크 테스트 (154개 체크) · 반복 실행 테스트 · 린트:

```bash
python3 scripts/smoke_test.py
python3 scripts/soak_test.py        # 결과: docs/stability.md
ruff check backend api scripts Bloomy-AI
```

또는:

```bash
./run.sh          # 서버 시작 (.env가 있으면 읽음)
./run.sh test     # 스모크 테스트
```

배포본과 같은 Claude 모드로 로컬 실행하려면 저장소 루트에 `.env`(깃에 올라가지 않음)를 만들고 `ANTHROPIC_API_KEY=...`를 적은 뒤 `./run.sh`를 실행합니다. 키가 없으면 같은 규칙의 규칙 기반으로 동작합니다.

## 구조

```
bloomy/
├── 01-기획서.md               # 서비스 기획서 (미션 산출물)
├── 02-요구-명세서.md          # 요구 명세서 + AI 활용 명세 (미션 산출물)
├── api/index.py               # Vercel Function 진입점 (FastAPI 껍질 → backend.dispatch 위임)
├── index.html                # → /learning/ 리다이렉트
├── learning/                 # 통합 앱 (Apple 스타일·다크모드·반응형, 아이 학습 + 부모 코칭 루프)
├── Bloomy-AI/                # RAG·코치 Agent·Memory 모듈 (RAG는 백엔드에 연결)
├── backend/
│   ├── main.py                # HTTP 서버 + 라우팅 (dispatch = 소켓 없이 테스트 가능) + /api/cron
│   ├── auth.py                # 이메일 ID + PBKDF2(200k) + HMAC 토큰(30일)
│   ├── store.py               # SQLite 저장소 (DATABASE_URL 있으면 store_pg로 자동 재바인딩)
│   ├── store_pg.py            # Postgres 저장소 (Vercel/Neon 운영용, store와 동일 API)
│   ├── catalog.py             # 큐레이션 콘텐츠(67종) + 4주 계획 생성(규칙 폴백)
│   ├── ai_bridge.py           # Bloomy-AI RAG + LLM(Claude) 연결 (실패 시 규칙 폴백)
│   ├── coach.py               # AI 코치 (LLM 선택 / 룰베이스 폴백, A·B·C 케이스)
│   ├── branch.py              # 분기 규칙 엔진 (C→B→A, 공백/중복 해소)
│   ├── learning.py            # 아이용 미니러닝 추천 (룰베이스)
│   ├── songs.py               # 오늘의 동요 (단계별 YouTube 공식 채널 1곡, 결정적 순환)
│   ├── scheduler.py           # 자동화 (매일 알림·리마인드·주간·월간)
│   └── data/                  # catalog.json(추천 후보) · content_guide.json(권·회차 안내) · songs.json(동요 52곡)
├── vercel.json                # Vercel Function + 크론(매일 00:00 UTC = 09:00 KST)
├── pyproject.toml             # Python 3.12 + entrypoint(api.index:app)
├── requirements.txt           # fastapi, psycopg[binary]
└── scripts/
    └── smoke_test.py
```

## 핵심 플로우

1. **가입** — 이메일(=ID) + 비밀번호. 실명 인증 없음(시터·가족 공유 목적).
2. **온보딩** — 나이(4~7세)·영어유치원 여부·노출 정도·세션 길이(10~120분) → 4주(20 학습일) 계획 초안 생성(부모 승인 후 활성화). 승인한 계획은 상단 **학습 계획** 메뉴에서 언제든 날짜별 진행 상태(완료·오늘·예정·기록 없음)와 함께 다시 볼 수 있음.
3. **매일 루프** — 오늘의 콘텐츠(링크/구입 안내, 카드에서 **전체 커리큘럼 보기**: 출판사 공식 단계 전체·권 순서·진도)와 **단계에 맞는 오늘의 동요 1곡**(YouTube 공식 채널 링크) 제공 → 부모가 아이와 함께 학습 → 4개 칩 + 메모로 기록 → AI 코치 메시지 + **이렇게 칭찬해 주세요**(영어 칭찬 표현·칭찬 방법, 앱 안 점수 없음).
   - **A** 계획대로 잘 진행 → 기분 좋은 독려 + 내일 리마인드
   - **B** fully 못 따라옴 → 쉬운 설명 + 내일 소규모 연습 + "하루 하루하면 말문이 트인다" 격려
   - **C** 구체적 피드백/수정 요청 → 분석 + 계획 자동 조정(repeat/swap/advance)
4. **주간 리포트** (일요일) · **월간 학습 성취 리포트** (1일) — 연속 학습일·새로 익힌 것·추이를 요금과 무관하게 안내.

## 환경 변수

| 변수 | 기본값 | 설명 |
|---|---|---|
| `DATABASE_URL` | — | **설정 시 Postgres 모드(Vercel/Neon), 미설정 시 SQLite 로컬 모드** |
| `BLOOMY_CRON_SECRET` / `CRON_SECRET` | — | `/api/cron` 인증 secret. Vercel Cron은 `CRON_SECRET`을 `Authorization: Bearer`로 보내므로 **`CRON_SECRET`만 설정해도 됨**(코드가 둘 다 인식) |
| `BLOOMY_PORT` / `--port` | `8787` | 포트 (로컬 표준라이브러리 서버) |
| `BLOOMY_HOST` / `--host` | `127.0.0.1` | 바인딩 주소 |
| `BLOOMY_DB` | `backend/bloomy.db` | SQLite 경로 (로컬 모드) |
| `BLOOMY_PEPPER` | 개발용 기본값 | 비밀번호 해시 pepper (운영 시 반드시 교체) |
| `BLOOMY_LLM_PROVIDER` | 자동 | `anthropic`(Claude) 또는 `openai`(호환). 미설정 시 키 존재로 추론 |
| `ANTHROPIC_API_KEY` | — | 설정 시 **Claude** 코칭 활성화 (`BLOOMY_LLM_PROVIDER=anthropic`) |
| `OPENAI_API_KEY` | — | 설정 시 OpenAI 호환 LLM 코칭 활성화 |
| `BLOOMY_LLM_BASE_URL` | 제공자별 | Anthropic `https://api.anthropic.com` / OpenAI `https://api.openai.com/v1` |
| `BLOOMY_LLM_MODEL` | 제공자별 | Anthropic `claude-haiku-5-5` / OpenAI `gpt-4o-mini` |
| `BLOOMY_TZ_OFFSET_HOURS` | `9` | 서비스 기준 시간대(UTC 오프셋). '오늘'·미래 날짜 검사·크론 날짜 계산 기준 (서버가 UTC여도 한국 날짜) |
| `BLOOMY_DAILY_TIME` | `09:00` | 매일 아침 알림 시각 (로컬 스케줄러) |

LLM 모드/룰베이스 모드 모두 동일한 A·B·C 케이스 규칙과 조정 동작을 따르며,
메시지 라벨과 배지는 실제로 쓴 쪽에 따라 "AI가 작성한…" 또는 "규칙 기반으로 작성한…"으로 구분됩니다.

## 기술 스택

- **두 가지 런타임, 하나의 코어**: 모든 로직은 `backend.dispatch()`에 모여 있어,
  - **로컬/개발**: Python 표준 라이브러리 `http.server` + SQLite (설치 0개)
  - **Vercel 운영**: FastAPI(ASGI) 껍질(`api/index.py`) + **Neon Postgres**(`store_pg.py`)

  이 둘은 동일한 dispatch를 호출해서 동작이 1:1 일치합니다. `DATABASE_URL` 유무로 저장소가 자동 전환됩니다.
- **선정 이유**: 기획 단계의 선택과 이유는 [`01-기획서.md` §8.2](01-기획서.md#82-기술-스택-선택과-이유), 구현하면서 바뀐 것(RAG 검색, LLM 모델)과 이유는 [`02-요구-명세서.md` §4.1](02-요구-명세서.md#41-기술-선택과-구현-중-변경).
- **프론트엔드**: 바닐라 JS SPA(오늘의 학습·학습 계획·리포트 등) — 프레임워크 없이 동작, 모바일 퍼스트. 루트의 `index.html` 등 정적 파일도 dispatch가 서빙(로컬·Vercel 동일).

## 배포 — Vercel

1. **Neon Postgres** 생성 (Vercel 대시보드 → Storage → Neon, 무료 티어) → `DATABASE_URL` 복사
2. 이 디렉토리를 git 리포지토리로 만들어 Vercel에 연결 (`vercel` CLI 또는 대시보드 import)
3. **환경 변수** 설정: `DATABASE_URL`, `BLOOMY_PEPPER`(무작위), `BLOOMY_CRON_SECRET`(무작위), `ANTHROPIC_API_KEY`(Claude, 없으면 규칙 기반으로 동작)
4. 배포 완료. Python 3.12(`.python-version`), FastAPI 프리셋이 `api/index.py`(`[tool.vercel] entrypoint`)를 자동 감지

자동화 (Vercel Cron):

- `vercel.json`의 크론이 **매일 00:00 UTC(=09:00 KST)**에 `/api/cron`을 호출
- 무료 플랜은 하루 1회 크론만 지원 → `daily` 잡이 **아침 알림 + 전날 미기록 리마인드 캐치업**을 함께 수행
  (21:00 리마인드·일요일 주간·1일 월간 잡은 로컬 스케줄러 모드에서 그대로 동작. 상위 플랜에서 추가 크론으로 확장 가능)
- 크론 인증: Vercel이 `Authorization: Bearer $CRON_SECRET`을 자동 첨부 → `BLOOMY_CRON_SECRET` 값과 일치하면 처리

로컬에서 Vercel 경로 검증 (이미 수행됨):

```bash
./.venv/bin/python -m uvicorn api.index:app --port 8000   # SQLite + FastAPI 조합
```

## 보안 · 윤리 메모

- 비밀번호: PBKDF2-HMAC-SHA256 200,000회 + 계정별 salt + pepper. 원문 미저장.
- 토큰: HMAC-SHA256 서명, 30일 만료.
- 개인정보 최소화: 아이의 **이름·생일 미수집**(닉네임만).
- 개인정보 동의: 가입 시 **수집·이용(AI 처리 포함) + 법정대리인(보호자) 동의 필수**, 버전·시각 기록.
  기존 가입자는 로그인 시 동의 화면을 먼저 거친다. 안내 문구는 `GET /api/privacy`(`backend/consent.py`) 단일 출처.
- 동의 철회 = 탈퇴: 내 계정 화면에서 비밀번호 확인 후 계정과 아이의 모든 데이터를 즉시 삭제(`POST /api/me/delete`).
- AI 가드레일: 발달 진단·의료 표현·효과 보증 금지, 콘텐츠 정보에만 근거, AI 생성 라벨 필수.

## 알려진 한계 (v1)

- Vercel 무료 플랜: 크론 하루 1회(21:00 리마인드는 아침 캐치업으로 대체), 서버리스 콜드 스타트 시 첫 요청이 느릴 수 있음
- 로컬 표준라이브러리 서버의 스케줄러는 프로세스 내 스레드(재시작 시 당일 잡 누락 가능)
- 온보딩 후 추가 아이 등록 UI 없음(API `/api/children` POST는 지원)
- 결제·요금 기능 없음(v0.5에서 제거, 학습 성취 리포트로 대체)
