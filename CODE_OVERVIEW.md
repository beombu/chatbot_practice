# AI Agent Chatbot 코드 설명

이 프로젝트는 쇼핑몰 API에 AI 상담 기능을 결합한 FastAPI 애플리케이션이다. 회원·상품·주문 데이터를 PostgreSQL에 저장하고, 사용자 질문을 분류해 주문 조회, 회원정보 조회 또는 정책 문서 RAG 검색으로 연결한다.

## 전체 구조

```text
HTTP 요청
   ↓
FastAPI Router
   ├─ 회원 / 상품 / 주문 → SQLAlchemy → PostgreSQL
   └─ 채팅
       ├─ Redis 의미 캐시 검색
       ├─ OpenAI로 질문 분류
       ├─ 주문 조회 / 회원정보 조회 / 정책 RAG 검색
       ├─ OpenAI 또는 로컬 Ollama로 답변 생성
       └─ 대화 저장 + Redis 캐싱
```

애플리케이션 진입점은 `app/main.py`다. 시작할 때 `.env`를 읽고 SQLAlchemy 테이블을 자동 생성한 뒤 다음 라우터를 등록한다.

- `/members`: 회원가입, 로그인, 내 정보
- `/products`: 상품 등록 및 검색
- `/orders`: 주문 생성 및 내 주문 조회
- `/chats`: AI 챗봇
- `/documents`: RAG 정책 문서 관리

## 프로젝트 파일 지도

```text
ai_agent_chatbot/
├─ app/
│  ├─ main.py                         # FastAPI 애플리케이션 생성 및 라우터 등록
│  ├─ database.py                     # SQLAlchemy 엔진, 세션, Base 설정
│  ├─ dependencies.py                 # DB 세션과 JWT 인증 의존성
│  ├─ models/__init__.py              # SQLAlchemy DB 모델
│  ├─ schemas/__init__.py             # API 요청·응답 Pydantic 모델
│  ├─ services/auth.py                # 비밀번호 해싱과 JWT 처리
│  ├─ routers/                        # HTTP API 엔드포인트
│  │  ├─ member.py
│  │  ├─ product.py
│  │  ├─ order.py
│  │  ├─ chat.py
│  │  └─ document.py
│  └─ ai/
│     ├─ classification/              # OpenAI Tool Calling 질문 분류
│     ├─ rag/                         # PGVector 검색, 응답 생성, 메모리, 캐시
│     └─ sllm_pinetunning/            # Ollama 호출 및 LoRA 실험 코드
├─ .env                               # 로컬 환경변수와 비밀값
├─ .gitignore                         # Git 제외 규칙
├─ requirements.txt                   # 웹 애플리케이션 의존성
├─ README.md                          # 기능 및 실행 방법 요약
├─ CODE_OVERVIEW.md                   # 현재 문서
└─ AGENTS.md                          # 저장소 작업 지침
```

`__init__.py` 파일들은 해당 디렉터리를 Python 패키지로 인식하게 한다. 현재 `app/__init__.py`, `app/ai/__init__.py`, `app/routers/__init__.py`, `app/services/__init__.py`는 별도 실행 로직 없이 패키지 경계를 표시한다.

## 파일별 상세 설명

### 루트 파일

| 파일 | 역할 | 주의사항 |
|---|---|---|
| `.env` | DB, JWT, OpenAI, Redis 등 실행 환경값을 제공한다. `app/main.py`가 가장 먼저 읽는다. | 인증 정보가 들어가므로 내용을 문서·로그·Git에 노출하면 안 된다. |
| `.gitignore` | 가상환경, Python 캐시, 빌드 결과, IDE 설정 등을 Git에서 제외한다. | 현재 `.env` 제외 규칙이 주석 처리되어 있으므로 실제 커밋 여부를 반드시 확인해야 한다. |
| `requirements.txt` | FastAPI, SQLAlchemy, OpenAI, LangChain, PGVector, Redis 등 서버 실행 패키지를 선언한다. | 버전이 고정되어 있지 않아 설치 시점에 따라 동작이 달라질 수 있다. |
| `README.md` | 제공 기능, 실행법, 질문 분류 방식, 향후 고도화 방향을 짧게 소개한다. | 빠른 시작 안내용이며 세부 구현은 이 문서를 참고한다. |
| `CODE_OVERVIEW.md` | 디렉터리·파일 역할, 요청 흐름, 현재 사용 여부와 주의점을 설명한다. | 코드 변경 시 함께 갱신해야 한다. |
| `AGENTS.md` | 이 저장소에서 코드를 수정하는 작업자를 위한 구조·스타일·테스트·보안 지침이다. | 애플리케이션 실행에는 관여하지 않는다. |

### 애플리케이션 시작과 공통 기반

| 파일 | 주요 객체·함수 | 설명 |
|---|---|---|
| `app/main.py` | `app`, `engine`, `Base.metadata.create_all()` | `.env`를 먼저 로드하고 DB 테이블을 만든 뒤 회원·상품·주문·채팅·문서 라우터를 FastAPI에 등록한다. `uvicorn app.main:app`의 진입점이다. |
| `app/database.py` | `engine`, `SessionLocal`, `Base` | `DATABASE_URL`로 SQLAlchemy 엔진을 생성한다. 요청용 세션 팩토리와 모든 ORM 모델의 부모 `Base`를 제공한다. |
| `app/dependencies.py` | `get_db()`, `get_current_member()` | 요청마다 DB 세션을 열고 종료한다. Bearer JWT의 `sub`에서 회원 ID를 읽어 실제 회원을 조회하며, 실패하면 401을 반환한다. |
| `app/services/auth.py` | `hash_password()`, `verify_password()`, `create_access_token()`, `decode_access_token()` | bcrypt로 비밀번호를 해싱·검증하고 `SECRET_KEY`, `ALGORITHM`, 만료 시간을 사용해 JWT를 발급·해석한다. |

### 데이터 모델과 API 계약

`app/models/__init__.py`는 PostgreSQL 테이블에 대응하는 ORM 모델을 정의한다.

| 모델 | 테이블 | 핵심 필드와 관계 |
|---|---|---|
| `Member` | `members` | 이메일, 해시 비밀번호, 이름, 나이. 상품·주문·채팅과 1:N 관계다. |
| `Product` | `products` | 이름, 카테고리, 가격, 재고, 등록 회원. 주문과 1:N 관계다. |
| `Order` | `orders` | 주문 회원, 상품, 수량, 생성 시각을 저장한다. |
| `Chat` | `chats` | 회원별 질문과 최종 AI 응답을 대화 이력으로 저장한다. |

`app/schemas/__init__.py`는 외부 요청과 응답의 형태를 정의한다.

- 회원: `MemberCreate`, `MemberResponse`, `LoginRequest`, `TokenResponse`
- 상품: `ProductCreate`, `ProductResponse`
- 주문: `OrderCreate`, `OrderResponse`
- 채팅: `ChatRequest`, `ChatResponse`
- RAG 문서: `DocumentCreate`, `DocumentResponse`, `DocumentChunk`, `DocumentChunkUpdate`

응답 스키마의 `from_attributes=True`는 SQLAlchemy 객체를 Pydantic 응답으로 변환할 수 있게 한다.

### HTTP 라우터

| 파일 | 엔드포인트 | 역할과 내부 흐름 |
|---|---|---|
| `app/routers/member.py` | `POST /members/signup` | 이메일 중복을 확인하고 비밀번호를 해싱한 뒤 회원을 생성한다. |
|  | `POST /members/login` | 이메일·비밀번호를 검증하고 회원 ID를 `sub`에 담은 JWT를 반환한다. |
|  | `GET /members/me` | 인증된 현재 회원 정보를 반환한다. |
| `app/routers/product.py` | `POST /products` | 인증 회원을 등록자로 지정해 상품을 생성한다. |
|  | `GET /products` | 이름과 카테고리의 대소문자 무시 부분 검색을 지원한다. |
| `app/routers/order.py` | `POST /orders` | 상품 존재와 재고를 확인하고 재고 차감과 주문 저장을 수행한다. 완료 후 해당 회원의 의미 캐시를 삭제한다. |
|  | `GET /orders/me` | 인증 회원 본인의 주문만 조회한다. |
| `app/routers/chat.py` | `POST /chats` | 의미 캐시 확인 → 질문 분류 → 주문·회원·정책 데이터 조회 → 응답 생성 → 캐시 및 DB 저장을 조정하는 핵심 라우터다. |
|  | `POST /chats/tunning` | Ollama의 `llama3.2:3b` 분류 결과를 시험한다. 일반 채팅 처리에는 사용되지 않는다. |
| `app/routers/document.py` | `POST /documents` | 입력 문장을 OpenAI 임베딩으로 변환해 PGVector에 추가한다. 현재 선언된 splitter는 적용하지 않는다. |
|  | `GET /documents` | `langchain_pg_embedding`에 저장된 청크 UUID와 본문을 조회한다. |
|  | `PUT /documents/{chunk_id}` | 기존 청크를 삭제하고 수정 문장을 새 UUID와 새 임베딩으로 저장한 뒤 의미 캐시 전체를 삭제한다. |

### 질문 분류 파일

| 파일 | 현재 상태 | 설명 |
|---|---|---|
| `app/ai/classification/classification_list.py` | 사용 중 | OpenAI Tool Calling이 선택할 `get_my_orders`, `get_my_profile`, `get_policy`의 이름과 설명을 선언한다. |
| `app/ai/classification/llm_calling.py` | 사용 중 | `gpt-4.1-nano`로 질문을 분류한다. 주문 데이터처럼 구조화된 참고 데이터를 자연어 답변으로 바꾸는 함수도 제공한다. |

분류 결과와 실제 처리 경로는 다음과 같다.

```text
get_my_orders  → PostgreSQL 주문 조회 → OpenAI 답변 생성
get_my_profile → PostgreSQL 회원 조회 → 로컬 Ollama 답변 생성
get_policy     → PGVector 정책 검색   → LangChain/OpenAI 답변 생성
분류 실패       → 현재 구현에서는 정책 RAG 경로로 진입
```

### RAG와 응답 생성 파일

| 파일 | 현재 상태 | 설명 |
|---|---|---|
| `app/ai/rag/vector_store.py` | 사용 중 | `text-embedding-3-small`과 `langchain_postgres.PGVector`를 묶는다. 컬렉션 이름은 `documents`이며 연결 문자열을 psycopg3 형식으로 변환한다. |
| `app/ai/rag/retriever.py` | Dense 검색 사용 중 | 질문 임베딩과 가까운 문서 3개를 찾고 관련성 점수 `0.4` 이상만 컨텍스트로 반환한다. BM25와 RRF 함수는 구현돼 있지만 현재 실행 코드는 주석 처리되어 있다. |
| `app/ai/rag/llm_calling_langchain.py` | 응답 생성 사용 중 | LangChain 프롬프트, `ChatOpenAI`, LCEL, 문자열 파서를 연결한다. 참고 데이터가 없으면 `응답불가합니다.`라고 답하도록 지시한다. LangChain 기반 분류 함수는 현재 비활성이다. |
| `app/ai/rag/memory.py` | 구현됐지만 비활성 | 회원의 최근 5개 `Chat`을 시간순 `HumanMessage`·`AIMessage` 목록으로 변환한다. 채팅 라우터의 호출부가 주석 처리되어 현재 응답에는 반영되지 않는다. |
| `app/ai/rag/semantic_cache.py` | 설정에 따라 사용 | Redis Stack의 RediSearch 벡터 인덱스를 사용해 회원별 유사 질문을 찾는다. 유사도 `0.9`, 기본 TTL 24시간이며 Redis 장애 시 캐시 없이 계속 동작한다. |

RAG 문서 검색 임계값 `0.4`와 의미 캐시 임계값 `0.9`는 서로 다른 목적이다. 전자는 답변 근거로 사용할 정책 문서를 고르고, 후자는 이전 답변을 그대로 재사용해도 될 만큼 질문이 유사한지 판단한다.

### 로컬 sLLM 파일

| 파일 | 현재 상태 | 설명 |
|---|---|---|
| `app/ai/sllm_pinetunning/sllm_model_request.py` | 회원정보 응답에 사용 중 | `localhost:11434`의 Ollama `llama3.2:3b`에 회원 데이터와 질문을 보내 자연어 응답을 생성한다. |
| `app/ai/sllm_pinetunning/sllm_classification.py` | 테스트 API에서 사용 | 같은 Ollama 모델로 질문을 세 분류 레이블 중 하나로 분류하고 출력 문자열을 후처리한다. |

디렉터리 이름의 `sllm_pinetunning`은 small LLM fine-tuning 실험 영역이며, `pinetunning`과 `tunning`은 `fine_tuning`, `tuning`의 오타다. 기존 import 경로와 실행 명령에 영향을 주므로 이름을 바꿀 때는 모든 참조를 함께 수정해야 한다.

### LoRA 학습·배포 실험 파일

이 폴더는 FastAPI 서버가 자동으로 실행하지 않는 오프라인 실험 도구다.

| 파일 | 역할 |
|---|---|
| `pinetunning/1.sllm_pinetunnig_data.py` | 주문·회원정보·정책 질문 예제를 만들고 3회 반복 증강해 `train_classification.jsonl`을 생성한다. |
| `pinetunning/2.sllm_lora_learnning.py` | Llama 3.2 3B Instruct를 불러와 LoRA SFT를 수행하고, 어댑터와 기본 모델을 병합해 로컬 디렉터리에 저장한다. GPU 환경을 전제로 한 설정이 포함돼 있다. |
| `pinetunning/3.tunning_model_upload.py` | 학습한 LoRA 어댑터와 병합 모델을 지정된 Hugging Face 저장소에 업로드한다. 실행 즉시 외부 저장소를 생성·변경한다. |
| `pinetunning/4.tunning_model_test.py` | Hugging Face 병합 모델과 Ollama 기본 모델의 분류 결과를 비교한다. import 시 병합 모델을 즉시 로드한다. |
| `pinetunning/Modelfile` | 병합 모델을 Ollama 모델로 만들 때 사용할 기본 모델 경로, temperature, context, system prompt를 정의한다. |
| `pinetunning/requirements.txt` | PyTorch CUDA 12.4, Transformers, PEFT, TRL, datasets 등 학습 전용 의존성을 선언한다. 루트 서버 의존성과 분리되어 있다. |

LoRA 실험의 산출물인 JSONL, 어댑터, 병합 모델은 용량이 크거나 외부 모델을 포함할 수 있으므로 일반 애플리케이션 소스와 분리해 관리하는 편이 안전하다.

## 데이터베이스와 인증

`app/database.py`는 `DATABASE_URL`로 SQLAlchemy 엔진과 DB 세션을 만든다.

DB 모델은 `app/models/__init__.py`에 정의되어 있다.

- `Member`: 이메일, 암호화된 비밀번호, 이름, 나이
- `Product`: 상품명, 카테고리, 가격, 재고, 등록 회원
- `Order`: 주문 회원, 상품, 수량
- `Chat`: 사용자 질문과 AI 응답 기록

회원과 상품·주문·채팅은 SQLAlchemy 관계로 연결되어 있다.

인증은 JWT Bearer 방식이다. `app/services/auth.py`에서 bcrypt로 비밀번호를 해싱하고 JWT를 발급한다. 보호된 API는 `app/dependencies.py`의 `get_current_member()`가 토큰을 해석한 후 DB에서 실제 회원을 확인한다.

## 일반 API

### 회원

`app/routers/member.py`에서 처리한다.

- `POST /members/signup`: 중복 이메일 확인 후 가입
- `POST /members/login`: 비밀번호 검증 후 JWT 발급
- `GET /members/me`: 로그인한 회원 정보 반환

### 상품

`app/routers/product.py`에서 처리한다.

- `POST /products`: 로그인 회원이 상품 등록
- `GET /products`: 상품명과 카테고리 부분 검색

### 주문

`app/routers/order.py`에서 처리한다.

- `POST /orders`: 상품과 재고를 확인한 다음 재고 차감 및 주문 생성
- `GET /orders/me`: 로그인 회원의 주문 조회
- 주문 후 해당 회원의 AI 캐시를 삭제해 오래된 주문 정보가 반환되지 않도록 처리

## 챗봇 핵심 흐름

핵심은 `app/routers/chat.py`의 `POST /chats`다.

1. Redis에서 현재 회원의 유사 질문을 검색한다.
2. 캐시가 있으면 LLM을 호출하지 않고 저장된 응답을 반환한다.
3. 캐시가 없으면 OpenAI `gpt-4.1-nano`가 질문을 분류한다.
4. 분류 결과에 따라 필요한 데이터를 준비한다.
5. LLM으로 자연어 응답을 생성한다.
6. 응답을 Redis와 `chats` 테이블에 저장한다.

분류 가능한 작업은 `app/ai/classification/classification_list.py`에 정의되어 있다.

- `get_my_orders`: 내 주문 질문
- `get_my_profile`: 내 회원정보 질문
- `get_policy`: 환불·교환·배송 정책 질문

분류 구현은 `app/ai/classification/llm_calling.py`에서 OpenAI Tool Calling을 사용한다.

분류 후 처리 방식은 다음과 같다.

- 주문 질문: DB에서 주문을 조회하고 OpenAI로 답변 생성
- 회원정보 질문: 회원정보를 조회하고 로컬 Ollama의 `llama3.2:3b`로 답변 생성
- 나머지 질문: PGVector에서 관련 정책을 검색하고 OpenAI로 답변 생성

현재 구현에서는 `get_policy`뿐 아니라 분류 실패 결과도 모두 RAG 검색 경로로 들어간다.

## RAG 문서 검색

`app/ai/rag/vector_store.py`는 다음 구성을 사용한다.

- 임베딩: OpenAI `text-embedding-3-small`
- 벡터 DB: PostgreSQL + pgvector
- 컬렉션: `documents`

`app/ai/rag/retriever.py`는 질문과 유사한 문서 최대 3개를 찾고, 유사도 `0.4` 이상인 문서만 답변 컨텍스트로 전달한다.

BM25와 RRF 하이브리드 검색 코드도 작성되어 있지만 현재 실행 경로에서는 주석 처리되어 있다. 따라서 실제 동작은 Dense Vector Search뿐이다.

### 문서 관리 API

`app/routers/document.py`에서 처리한다.

- `POST /documents`: 텍스트 임베딩 및 저장
- `GET /documents`: 저장된 청크 조회
- `PUT /documents/{chunk_id}`: 기존 청크 삭제 후 새 텍스트 재임베딩

수정 시 기존 UUID를 유지하지 않고 새 UUID를 발급한다. 정책이 변경되면 이전 답변이 유효하지 않을 수 있으므로 Redis 캐시 전체를 비운다.

500자 단위 청킹 설정은 선언되어 있지만 현재 `POST /documents`에서는 사용되지 않고 입력 문자열을 그대로 저장한다.

## 의미 기반 캐시

`app/ai/rag/semantic_cache.py`는 Redis Stack의 벡터 검색을 이용한다.

- 회원별 캐시 분리
- 질문을 `text-embedding-3-small`로 임베딩
- 유사도 `0.9` 이상이면 캐시 적중
- 기본 TTL 24시간
- 캐시 적중 시 TTL 연장
- Redis 연결 실패 시 캐시 없이 정상 동작
- `USE_SEMANTIC_CACHE=false`로 비활성화 가능

일반 문자열 일치가 아니라 의미가 매우 비슷한 질문도 같은 답변을 재사용하는 방식이다.

## 아직 활성화되지 않은 기능

최근 5턴을 가져오는 대화 메모리가 `app/ai/rag/memory.py`에 구현되어 있지만 채팅 라우터에서는 주석 처리되어 있다.

`POST /chats/tunning`은 `app/ai/sllm_pinetunning/sllm_classification.py`의 로컬 Llama 분류기를 시험하는 API다. 이름의 `tunning`, `pinetunning` 등은 각각 `tuning`, `fine_tuning`의 오타지만 동작 자체에는 영향이 없다.

## 현재 코드에서 주의할 점

- 문서 등록·조회·수정 API에 인증이 없어 누구나 정책 문서를 변경할 수 있다.
- 주문 수량이 0 이하인지 검증하지 않아 음수 주문으로 재고가 증가할 수 있다.
- 동시 주문 시 재고 조회와 차감 사이에 경쟁 조건이 발생할 수 있다.
- 채팅 라우터가 다른 라우터 함수인 `my_orders()`, `my_page()`를 직접 호출한다. 공통 비즈니스 로직은 서비스 계층으로 분리하는 것이 좋다.
- README에는 상품 상세 조회가 적혀 있지만 실제 상세 조회 API는 없다.
- `print()`로 action, 주문, 회원 객체 등을 출력해 운영 로그에 개인정보가 남을 가능성이 있다.
- 회원정보 답변은 로컬 Ollama가 생성하지만 질문 분류와 캐시용 질문 임베딩은 먼저 OpenAI로 전송된다.
- 자동화된 테스트가 아직 없다.
- 서버 시작 때마다 `Base.metadata.create_all()`을 실행하며 별도의 마이그레이션 도구는 없다.

## 정리

학습·프로토타입 관점에서는 인증, CRUD, Tool Calling, RAG, 로컬 sLLM, 의미 캐시를 한 프로젝트에서 실험할 수 있게 구성되어 있다.

운영 환경에 사용하려면 입력 검증, 주문 트랜잭션 동시성, 문서 API 권한, 로그 보안, 서비스 계층 분리와 테스트 보강을 우선하는 것이 좋다.
