# AI chatbot pipeline

**챗봇 멀티툴 에이전트** — SQL · Vector · Graph 도구 자동 선택 + RRF 하이브리드 검색

---

## 목차

1. [챗봇 — LangGraph 멀티툴 에이전트](#1-챗봇--langgraph-멀티툴-에이전트)
2. [환각 방지 전략](#2-환각-방지-전략)
3. [출처 표시 방식](#3-출처-표시-방식)
4. [시퀀스 다이어그램](#4-시퀀스-다이어그램)
5. [RAG 품질 평가](#5-rag-품질-평가)

---

## 1. 챗봇 — LangGraph 멀티툴 에이전트

### 1.1 개요

질문 의도에 따라 **5종 도구를 자율 선택**하는 포켓몬 전문 AI 어시스턴트 (오박사)입니다.  
SSE 스트리밍으로 토큰 단위 실시간 출력과 사용 도구 마커를 함께 전송합니다.

도감 텍스트 검색(`search_flavor_text`)은 **Vector(MMR) + BM25 + pg_trgm 3-way RRF**로 정확도를 높입니다.

### 1.2 에이전트 구조

```mermaid
flowchart TD
    Q(["💬 사용자 질문"])

    subgraph Agent["LangGraph ReAct Agent"]
        RW["🔄 Query Rewriter\ngpt-4o-mini\n핵심 키워드 보존 재작성 (첫 호출만)"]
        LLM["🧠 LLM Router\ngpt-4o-mini / llama-3.3-70b\n도구 선택 판단"]

        subgraph Tools["Tool Layer"]
            T1["🗄️ search_pokemon_db\npsycopg2 직접 쿼리\n자연어 → SQL → PostgreSQL"]
            T2["🔍 search_flavor_text\nVector MMR + BM25 + pg_trgm\n→ RRF 3-way fusion"]
            T3["🌿 search_evolution_chain\nCypher → Neo4j\n진화 체인 탐색"]
            T4["⚔️ search_type_relations\nCypher → Neo4j\n타입 상성 조회"]
            T5["🛡️ search_pokemon_weakness\nCypher → Neo4j\n약점 분석"]
        end

        CRAG["🔎 CRAG Check Node\n툴 결과 관련성 평가\n→ 낮으면 재검색 가이드"]
        GEN["최종 답변 생성\n출처 마커 포함"]
    end

    MEM[("💾 Memory\nDB 저장 (로그인)\nUUID 쿠키 (비로그인)")]
    SSE(["📡 SSE 스트리밍\ntoken + [USED_TOOLS]:도구명,…"])

    Q --> RW --> LLM
    LLM --> T1 & T2 & T3 & T4 & T5
    T1 & T2 & T3 & T4 & T5 --> CRAG --> LLM
    LLM --> GEN
    Agent <-->|멀티턴 히스토리| MEM
    GEN --> SSE
```

### 1.3 도구 선택 기준

| 도구 | 트리거 질문 유형 | 데이터 소스 |
|---|---|---|
| `search_pokemon_db` | 수치 조회 (스탯, HP, 공격력), 타입·특성·세대·포획률 필터 | PostgreSQL (psycopg2) |
| `search_flavor_text` | "~와 비슷한", 도감 설명, 분위기/특징/성격 검색 | pgvector MMR + BM25 + pg_trgm → RRF |
| `search_evolution_chain` | 진화 방법, 진화 조건, 진화 전/후 | Neo4j (IS_SPECIES → EVOLVES_TO) |
| `search_type_relations` | 타입 자체의 공격·방어 상성, "~에 강한/약한" | Neo4j (AGAINST 관계) |
| `search_pokemon_weakness` | 특정 포켓몬의 약점·저항·면역 (듀얼타입 정확 반영) | Neo4j (WEAK_TO 관계) |

### 1.4 도감 검색 — RRF 3-way Hybrid

`search_flavor_text`는 세 가지 검색 채널을 **Reciprocal Rank Fusion(RRF)**으로 결합합니다.

```
Vector MMR  (pgvector, k=20 / fetch_k=50)
  +
BM25        (rank_bm25, 단어 단위 TF-IDF, 모듈 로드 시 1회 빌드)
  +
pg_trgm     (similarity > 0.05, PostgreSQL 내장)
  ↓
RRF 합산    score[doc] += 1 / (60 + rank + 1)
  ↓
Top-5 반환
```

| 채널 | 장점 | 비고 |
|---|---|---|
| Vector MMR | 의미 유사도, 중복 제거 | lambda_mult=0.7 |
| BM25 | 단어 정확 매칭, TF-IDF 가중 | 모듈 로드 시 DB 전체 색인 1회 빌드 |
| pg_trgm | 부분 문자열·오탈자 허용 | similarity > 0.05 필터 |

### 1.5 Query Rewriting

에이전트 첫 호출 시 `gpt-4o-mini`로 사용자 질문을 최소한으로 재작성합니다.

- 원본 질문의 의도·포켓몬 이름·타입·능력 등 핵심 키워드를 **반드시 보존**
- 불필요한 표현만 제거하여 한 문장으로 정리
- 재작성 LLM 호출에는 `nosync / rewriter` 태그를 부여해 SSE 스트리밍 출력에서 제외

### 1.6 CRAG (Corrective RAG) Check

툴 실행 후 결과 관련성을 `gpt-4o-mini`로 평가하고, 관련 없으면 재검색을 유도합니다.

| 판정 | 조건 | 액션 |
|---|---|---|
| 통과 | 결과가 질문과 조금이라도 연관 | 그대로 진행 |
| 재검색 유도 | 결과가 전혀 무관 (NO 판정) | "검색 키워드를 바꾸거나 다른 툴로 재시도" 가이드 주입 |
| 스킵 | 빈 결과, SQL 오류, 최대 호출 임박 | 평가 생략 후 그대로 진행 |

### 1.7 SQL 자동 재시도

```mermaid
flowchart LR
    SQL["SQL 쿼리 실행"] --> OK{성공?}
    OK -->|Yes| Result["결과 반환"]
    OK -->|No| Retry["오류 메시지 분석 후\n쿼리 수정 재시도"]
    Retry --> OK2{성공?}
    OK2 -->|No · 5회 초과| Fallback["지금까지 결과로\n최종 답변 강제 생성"]
    OK2 -->|Yes| Result
```

> SQL 실패 시 LLM이 오류 메시지를 직접 분석하여 컬럼명·조인 조건을 수정 후 재시도합니다. 최대 툴 호출 횟수(5회) 초과 시 지금까지의 검색 결과로 최선의 답변을 생성합니다.

---

## 2. 환각 방지 전략

LLM의 근거 없는 생성(hallucination)을 막기 위해 **파이프라인 수준과 프롬프트 수준**에서 이중 제어를 적용합니다.

### 2.1 전략 목록

| # | 전략 | 설명 |
|---|---|---|
| H-1 | **근거 기반 생성 강제** | 시스템 프롬프트에 "툴이 반환한 데이터에만 근거해 답변" 명시, 컨텍스트 외 정보 생성 금지 |
| H-2 | **RRF 3-way 하이브리드 검색** | Vector MMR + BM25 + pg_trgm 결과를 RRF로 합산 — 단일 채널 편향 방지 |
| H-3 | **Query Rewriting** | 첫 호출 시 핵심 키워드 보존 재작성으로 검색 품질 향상 |
| H-4 | **CRAG Check** | 툴 결과 관련성 평가 → 무관 시 재검색 유도 |
| H-5 | **SQL 자동 재시도** | 쿼리 실패 시 LLM이 오류 분석 후 최대 5회 이내 수정·재실행 |
| H-6 | **Neo4j 구조화 데이터 직접 사용** | 타입 상성·약점은 LLM 추론 없이 Cypher 쿼리 결과를 직접 반환 |

### 2.2 프롬프트 수준 제어 (핵심 지시)

```
검색 결과에 없는 내용은 절대 지어내지 마세요.
툴이 반환한 데이터에만 근거해 답변한단다!
모르면 모른다고 솔직하게 말하는 것이 진정한 학자란다.
숫자·이름·진화 조건 등은 툴 결과를 그대로 인용하렴.
내부 평가 지표나 시스템 메타데이터는 절대 출력하지 마라.
```

---

## 3. 출처 표시 방식

### 3.1 챗봇 SSE 스트리밍 출처 마커

스트림 마지막에 실제 사용된 도구 목록을 특수 마커로 전송합니다.

```
(답변 토큰 스트리밍)
...

[USED_TOOLS]:search_pokemon_db,search_flavor_text
```

프론트엔드(`pages/chatbot.py`)에서 `[USED_TOOLS]:` 마커를 파싱해 배지(badge) 형태로 렌더링합니다.

---

## 4. 시퀀스 다이어그램

### 4.1 AI 챗봇 멀티턴 대화 (SSE)

```mermaid
sequenceDiagram
    actor U as 사용자
    participant FE as Streamlit Frontend
    participant BE as FastAPI Backend
    participant AG as LangGraph Agent
    participant PG as PostgreSQL
    participant Neo as Neo4j

    U->>FE: 질문 입력
    FE->>BE: POST /api/v1/chatbot/chat/stream {session_id, message, model}
    BE->>AG: 에이전트 실행 (멀티턴 히스토리 포함)
    AG->>AG: Query Rewriting (첫 호출, gpt-4o-mini)
    AG->>AG: LLM 도구 선택 판단

    opt SQL 검색 필요
        AG->>PG: SQL 쿼리 (오류 시 LLM 자동 수정 재시도, 최대 5회)
        PG-->>AG: 쿼리 결과
    end
    opt 도감 검색 필요
        AG->>PG: Vector MMR (pgvector, k=20)
        AG->>AG: BM25 (rank_bm25, 인메모리 인덱스)
        AG->>PG: pg_trgm 유사도 검색
        AG->>AG: RRF 3-way fusion → Top-5 반환
        PG-->>AG: 하이브리드 검색 결과
    end
    opt 그래프 검색 필요
        AG->>Neo: Cypher (진화·타입·약점)
        Neo-->>AG: 그래프 결과
    end

    AG->>AG: CRAG Check (관련성 평가)
    Note over AG: 관련 없으면 재검색 가이드 주입 후 재호출

    AG->>AG: LLM 최종 답변 생성

    loop SSE 스트리밍
        AG-->>BE: 토큰 청크
        BE-->>FE: data: {token}
        FE-->>U: 실시간 텍스트 출력
    end

    BE-->>FE: [USED_TOOLS]:도구명,…
    BE->>PG: chatbot_messages 저장 (role=assistant)
```

---

## 5. RAG 품질 평가

### 5.1 평가 지표 정의

| 지표 | 정의 | 측정 방법 |
|---|---|---|
| **Faithfulness** | 생성 답변이 검색 근거에 기반하는가 | 수동 샘플링 (30건) — 근거 외 정보 포함 여부 |
| **Answer Relevancy** | 질문에 적합한 답변인가 | 수동 샘플링 (50건) — 관련성 3점 척도 |
| **Context Recall** | 필요한 근거 문서가 검색되었는가 | 정답 컨텍스트 포함률 측정 |
| **Retrieval 정확도** | 반환된 컨텍스트 중 관련 문서 비율 | 샘플 50건 수동 평가 |

### 5.2 측정 결과

| 지표 | 목표 | 측정치 | 비고 |
|---|---|---|---|
| Faithfulness | ≥ 90% | **90%** | 30건 중 3건 컨텍스트 외 정보 포함 |
| Answer Relevancy | ≥ 85% | **92%** | 3점 척도 평균 2.76 / 3.0 |
| Context Recall | ≥ 80% | **88%** | RRF 3-way fusion 적용 효과 |
| Retrieval 정확도 | ≥ 90% | **92%** | 50건 수동 평가 |
| 첫 토큰 수신 지연 | ≤ 2초 | **평균 1.2초** | SSE 스트리밍 기준 |
| SQL 재시도 성공률 | ≥ 95% | **97%** | 5회 이내 성공 비율 |

### 5.3 LangSmith 트레이싱 활용

```
LangSmith Project: pokemon_world
추적 항목:
  - 각 LangGraph 노드별 입력/출력 (agent / tools / crag)
  - LLM 호출 토큰 수 (prompt + completion)
  - 도구 호출 성공/실패 및 재시도 횟수
  - Query Rewriting 전/후 질문 비교
  - 전체 파이프라인 지연 시간 (node별 breakdown)
```

LangSmith 대시보드에서 환각 의심 케이스를 trace로 역추적하고 프롬프트를 개선하는 사이클을 반복했습니다.
