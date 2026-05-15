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

### 5-1. 현재 구현

현재 배틀 봇은 기본 상황 판단 + Groq LLM 전략 모드를 지원합니다.

- **기본 모드**: 15% 확률로 교체, 나머지는 4개 기술 중 무작위 선택
- **LLM 전략 모드**: 배틀 상태 JSON을 Groq에 전달하고 최적 기술 선택을 반환받음

```python
# Groq에 전달하는 배틀 상태 JSON 예시
{
    "my_pokemon": {"name": "리자몽", "hp": 0.6, "types": ["fire", "flying"]},
    "opponent": {"name": "가디안", "hp": 0.8, "types": ["fairy"]},
    "available_moves": ["불꽃방사", "에어슬래시", "드래곤클로", "아이언테일"],
    "turn": 3
}
```

### 5-2. LangGraph 고도화 계획 ⚠️ 미구현

> 아래는 프로젝트 기간 내 미구현된 향후 개선 로드맵입니다. 현재 봇은 기본 모드(랜덤 선택)와 Groq LLM 호출 모드만 동작합니다.

기존 랜덤 봇을 LangGraph 기반 지능형 전략 봇으로 고도화하는 계획입니다.

```mermaid
flowchart TD
    START(["배틀 턴 시작"])
    CTX["Node 1: Context Builder\n배틀 상태를 LLM 친화적 텍스트로 요약"]
    ANA["Node 2: Strategic Analyzer\n타입 상성, 위협 요소, 교체 필요성 분석"]
    ACT["Node 3: Action Selector\n유효한 행동 리스트 중 최적 하나 선택"]
    END(["행동 반환 (move / switch)"])

    START --> CTX --> ANA --> ACT --> END
```

| 노드 | 역할 |
|---|---|
| Context Builder | `BattlePokemon` 객체 및 배틀 데이터를 JSON/Markdown으로 요약 |
| Strategic Analyzer | 타입 상성, HP 위협, 교체 필요성을 분석하는 추론 노드 |
| Action Selector | 분석된 내용을 바탕으로 최적 행동을 결정 |

**개발 로드맵**

| 단계 | 내용 |
|---|---|
| 1단계 | `frontend/battle/llm.py` 내 LangChain/LangGraph 설정, 배틀 상황 요약 프롬프트 설계 |
| 2단계 | 배틀 전용 `State` 정의, LLM 답변을 `dict` 형식으로 파싱하는 파서 구현 |
| 3단계 | `trainer_bot.py`와 LangGraph 워크플로우 연결, 실제 배틀 테스트 |
| 4단계 | 관장마다 서로 다른 전략(페르소나) 부여, RAG 기반 상성·도감 정보 활용 고도화 |

