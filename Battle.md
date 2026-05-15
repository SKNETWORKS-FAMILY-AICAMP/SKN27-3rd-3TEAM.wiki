포켓몬 1v1 턴제 배틀 시뮬레이터 — Groq LLM 기반 전략 봇과 체육관 리더 9인

---

## 목차

1. [개요](#1-개요)
2. [시스템 아키텍처](#2-시스템-아키텍처)
3. [시퀀스 다이어그램](#3-시퀀스-다이어그램)
4. [배틀 로직](#4-배틀-로직)
5. [LLM 배틀 봇](#5-llm-배틀-봇)

---

## 1. 개요

| 모드 | 화면 | 설명 |
|---|---|---|
| 1v1 배틀 시뮬레이터 | `pages/battle.py` | 포켓몬 최대 3마리 선택 → 체육관 리더 9인과 배틀 |

| 항목 | 내용 |
|---|---|
| 배틀 엔진 | `backend/battle/common/processor.py` |
| LLM 전략 봇 | Groq `llama-3.3-70b-versatile` |
| 타입 상성 | Neo4j 데이터베이스에서 로드|
| 데미지 계산 | 스탯 · 자속 · 타입 상성 · 급소 · 상태이상 |

---

## 2. 시스템 아키텍처

```mermaid
flowchart LR
    USER["사용자\n브라우저"]

    subgraph FE["Frontend"]
        B1["pages/battle.py\n1v1 시뮬레이터"]
    end

    subgraph BE["Backend"]
        ROUTER["routers/battle.py\n배틀 API"]
        SVC["battle/common/processor.py\n배틀 로직 처리"]
    end

    subgraph DB["Data Layer"]
        NEO4J[("Neo4j\ntype_efficacy\nATTACK_EFFECTIVE 관계")]
        PG[("PostgreSQL\n포켓몬 스탯/기술")]
    end

    subgraph EXT["외부 서비스"]
        GROQ["Groq LLM\nllama-3.3-70b\n전략 봇"]
    end

    USER --> B1
    B1 --> ROUTER
    ROUTER --> SVC
    SVC --> NEO4J
    SVC --> PG
    SVC <--> GROQ
```

---

## 3. 시퀀스 다이어그램

### 3-1. 전체 배틀 흐름 (Phase 0~8)

```mermaid
sequenceDiagram
    actor Player
    participant BattleSystem
    participant Database
    participant LLM_Bot

    Note over Player, LLM_Bot: Phase 0: 배틀 준비 및 엔트리 설정
    Player->>BattleSystem: 최종 진화체 포켓몬 1마리 및 기술 4개 선택
    BattleSystem->>Database: 플레이어 포켓몬 스탯 및 기술 위력/명중률 조회
    Database-->>BattleSystem: 플레이어 데이터 적재
    BattleSystem->>LLM_Bot: 실전 포켓몬 및 기술 세팅 프롬프트 주입 (페르소나 부여)
    BattleSystem->>Database: LLM 포켓몬 스탯 및 기술 정보 조회
    Database-->>BattleSystem: LLM 데이터 적재

    Note over Player, LLM_Bot: Phase 1: 배틀 시작
    BattleSystem->>Player: 배틀 시작 알림 (UI 렌더링)

    loop 배틀 진행 (양쪽 중 하나가 기절할 때까지)
        Note over Player, LLM_Bot: Phase 2: 커맨드 입력
        Player->>BattleSystem: 기술(Move) 선택
        BattleSystem->>LLM_Bot: 현재 턴의 배틀 상태 전달 (양측 남은 체력, 타입 상성 등)
        LLM_Bot-->>BattleSystem: 상황 판단 후 실전 기술(Move) 선택 및 반환

        Note over BattleSystem: Phase 3: 턴 순서 판정
        BattleSystem->>BattleSystem: 양측 스피드 스탯 비교 및 선공/후공 결정

        Note over BattleSystem: Phase 4-A: 선공 포켓몬의 공격
        BattleSystem->>Database: 기술 상성 배율(type_efficacy) 조회
        Database-->>BattleSystem: 상성 결과 반환
        BattleSystem->>BattleSystem: 데미지 계산 및 후공 포켓몬 HP 차감
        BattleSystem->>Player: 선공 결과 메세지 출력 (UI 업데이트)

        alt 후공 포켓몬 HP <= 0
            BattleSystem->>BattleSystem: 후공 포켓몬 기절 판정
        else 후공 포켓몬 생존
            Note over BattleSystem: Phase 4-B: 후공 포켓몬의 공격
            BattleSystem->>Database: 기술 상성 배율(type_efficacy) 조회
            Database-->>BattleSystem: 상성 결과 반환
            BattleSystem->>BattleSystem: 데미지 계산 및 선공 포켓몬 HP 차감
            BattleSystem->>Player: 후공 결과 메세지 출력 (UI 업데이트)

            opt 선공 포켓몬 HP <= 0
                BattleSystem->>BattleSystem: 선공 포켓몬 기절 판정
            end
        end
    end

    Note over Player, LLM_Bot: Phase 8: 배틀 종료
    BattleSystem->>Player: 승패 결과 출력
```

---

## 4. 배틀 로직

### 4-1. 선후공 판단
```mermaid
flowchart TD
    Start([<입력>\n현재 출전중인 포켓몬\n양측의 행동 결정 사항]) --> SpeedCalc[선공/후공 결정]
    
    SpeedCalc --> Priority{우선순위 비교}
    Priority -- "사용자 > 봇" --> UserFirst[사용자 선공]
    Priority -- "사용자 < 봇" --> BotFirst[봇 선공]
    Priority -- "동일" --> BaseSpeed{실제 스피드 비교}
    BaseSpeed --> |랭크/마비 보정 적용| FinalSpeed
    FinalSpeed -- "사용자 >= 봇" --> UserFirst --> Finalstate
    FinalSpeed -- "사용자 < 봇" --> BotFirst --> Finalstate
    Finalstate([최종 행동 순서])
```

### 4-2. 턴 진행
```mermaid
flowchart TD
    Start([<입력>\n최종 행동 순서\n출전 포켓몬 상태]) --> ExecFirst[선공 측 행동]
    subgraph MoveExecution [MoveProcessor]
        ExecFirst --> CheckSwitch{교체인가?}
        CheckSwitch -- Yes --> LogSwitch[교체 로그 기록]
        CheckSwitch -- No --> CheckAilment{행동 방해 상태?}
        CheckAilment -- "마비/잠듦/얼음/혼란" --> AilmentFail{행동 불능?}
        AilmentFail -- Yes --> LogFail[불능 로그 기록]
        AilmentFail -- No --> Accuracy{명중 판정}
        
        Accuracy -- Miss --> LogMiss[빗나감 로그 기록]
        Accuracy -- Hit --> DmgCalc1[데미지 계산]
        
        subgraph DamageFormula [데미지 계산 디테일]
            DmgCalc1 --> BaseDmg[기본 데미지: 2*L/5+2 * P * A/D / 50 + 2]
            BaseDmg --> Multipliers[보정: STAB / 타입 상성 / 화상 / 급소]
        end

        Multipliers --> ApplyResult1[HP 반영 및 부가 효과 처리]
        ApplyResult1 --> |스탯 변화 / 상태이상 부여 / 흡혈| LogResult1[최종 실행 로그 저장]

    end

    LogResult1 --> CheckFaint1{수비자 기절?}
    LogSwitch --> CheckFaint1
    LogFail --> CheckFaint1
    LogMiss --> CheckFaint1

    CheckFaint1 -- No --> CheckFlinch{풀죽음 상태?}
    CheckFlinch -- Yes --> LogFlinch[풀죽음 로그 기록] --> EndTurn[턴 종료 처리]
    CheckFlinch -- No --> ExecSecond[두 번째 공격자 기술 실행]
    
    ExecSecond --> MoveExecution2[MoveProcessor.execute\n재실행] --> EndTurn
    
    CheckFaint1 -- Yes --> EndTurn[턴 종료 처리]

    subgraph ResidualStage [턴 종료 효과 처리]
        EndTurn --> BurnPoison{독/화상 상태?}
        BurnPoison -- "Yes" --> ApplyResDmg[최대 HP 1/8 또는 1/16 데미지]
        BurnPoison -- "No" --> BattleOverCheck{파티 전멸 여부 확인}
        ApplyResDmg --> BattleOverCheck
    end
    BattleOverCheck --> Finish([결과 메시지 리스트 반환])
```


### 4-3. 타입 상성 조회 (Neo4j)

```cypher
MATCH (t1:Type)-[r:ATTACK_EFFECTIVE]->(t2:Type)
RETURN t1.type_id as atk, t2.type_id as def, r.damage_factor as factor
```

### 4-4. 상태이상 처리

배틀 턴마다 상태이상 조건을 처리합니다.

| 상태 | 효과 |
|---|---|
| 독 (Poison) | 매 턴 최대 HP의 1/8 감소 |
| 마비 (Paralysis) | 스피드 50% 감소, 25% 확률로 행동 불능 |
| 수면 (Sleep) | 1~3턴 행동 불능 |
| 화상 (Burn) | 매 턴 최대 HP의 1/16 감소, 물리 공격 50% 감소 |
| 얼음 (Freeze) | 20% 확률로 해동 전까지 행동 불능 |

### 4-5. 데미지 계산 공식

```
base_damage = (((2 * level / 5 + 2) * power * (attacker_stat / defender_stat)) / 50 + 2)
final_damage = base_damage * stab_multiplier * type_eff * burn_multiplier
```

| 요소 | 설명 |
|---|---|
| `power` | 기술 고유 위력 |
| `attcker_stat` & `defender_stat` | 기술 관련 스탯 |
| `stab_multiplier ` | 자속 일치 보정 (Same Type Attack Bonus) — 1.5배 |
| `type_eff ` | Neo4j `ATTACK_EFFECTIVE` 관계에서 조회 (0.25 / 0.5 / 1 / 2 / 4배) |
| `burn_multiplier ` | 화상 상태이상 보정 — 0.5배 |

---

## 5. LLM 배틀 봇

## 5-1. 현재 구현

### 1.1. 기술 스택
*   **추론 엔진**: Groq API (Llama-3.3-70B-Versatile 모델)
*   **오케스트레이션**: LangChain, LangGraph
*   **데이터 소스**: Neo4j Graph DB (포켓몬 스탯, 기술, 타입 정보)
*   **상태 관리**: LangGraph `TypedDict` 기반의 `BattleState` 활용

### 1.2 핵심 아키텍처
*   **단일 노드 추론 (`fast_decision_node`)**: 실시간 배틀의 빠른 응답성을 위해 분석과 결정을 단일 노드로 통합하여 처리합니다.
*   **배틀 상황 요약**: 현재 출전 중인 포켓몬의 상세 스탯, 타입, 기술 정보 및 교체 가능한 아군 파티 정보를 LLM 친화적인 텍스트 데이터로 변환하여 전달합니다.
*   **구조화된 출력**: 정규표현식과 JSON 파싱을 통해 LLM의 답변에서 `action_type`(기술/교체) 및 `action_name`을 정확히 추출합니다.

### 1.3 주요 기능
*   **전략적 기술 선택**: 단순 위력뿐만 아니라 타입 상성을 고려한 기술 선택을 시도합니다.
*   **사전 행동 결정 (Pre-decision)**: 프론트엔드에서 사용자가 입력 대기 중인 시간에 백엔드에서 미리 봇의 행동을 계산하여 지연 시간을 최소화합니다.
*   **랜덤 폴백 (Fallback)**: API 오류나 LLM 응답 실패 시 기존의 랜덤 로직으로 즉시 전환되어 게임 흐름을 유지합니다.

## 5-2. LangGraph 고도화 계획 ⚠️ 미구현

현재의 단일 노드 구조를 다단계 추론 및 외부 지식 기반 시스템으로 확장할 계획입니다.

### 2.1 다단계 추론 노드 확장
*   **Strategic Analysis Node**: 현재 배틀의 유리/불리 상황을 정밀 분석.
*   **Opponent Prediction Node**: 상대방(플레이어)이 다음 턴에 행할 가능성이 높은 행동을 예측.
*   **Action Selection Node**: 분석과 예측을 바탕으로 가장 승률이 높은 행동을 최종 선택.

### 2.2 RAG (Retrieval-Augmented Generation) 통합
*   LLM의 내부 지식(Hallucination 위험)에만 의존하지 않고, Neo4j DB를 통해 실시간으로 타입 상성 배율 및 특정 기술의 부가 효과 데이터를 조회하여 프롬프트에 제공함으로써 판단의 정확도를 높입니다.

### 2.3 관장별 페르소나 및 고유 전략
*   각 관장에게 고유의 배틀 페르소나를 부여합니다.
    *   **웅이 (바위 타입)**: 방어력 랭크업 기술과 장기전 중심의 전략.
    *   **이슬이 (물 타입)**: 스피드 중심의 속전속결 및 상태이상 활용.

### 3.4 배틀 메모리 및 패턴 인식
*   현재 턴의 데이터뿐만 아니라, 해당 배틀에서 발생한 이전 턴들의 히스토리를 요약하여 유지함으로써 플레이어의 교체 패턴이나 기술 사용 경향을 분석하여 대응합니다.
