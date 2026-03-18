# Module 04: Fault Injection 이론

> **시리즈**: AUTOGLITCH Voltage Glitching Roadmap
> **대상 타깃**: PE204 (Ingenic T31L, MIPS XBurst)
> **예상 소요**: 2--3주
> **선수 조건**: Module 03 완료 (하드웨어 보안 개론)
> **환경**: Raspberry Pi + UART 접근 + AUTOGLITCH 프레임워크

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

| # | 목표 | 검증 방법 |
|---|------|----------|
| O1 | FI 4대 방법(전압, 클럭, EM, 레이저)의 물리적 원리와 장단점을 비교표로 정리할 수 있다 | 핵심 개념 테이블 참조 |
| O2 | 전압 글리칭의 물리적 메커니즘(setup/hold time violation -> bit flip -> instruction skip)을 단계별로 설명할 수 있다 | 체크포인트 Q1 |
| O3 | AUTOGLITCH의 Fault Taxonomy(FaultClass 6+1개, ExploitPrimitiveType 7개)를 이해하고 매핑 관계를 설명할 수 있다 | 실습 4-1, 체크포인트 Q3 |
| O4 | 글리치 파라미터 공간(width, offset, voltage, repeat, ext_offset)의 물리적 의미와 안전 범위를 설명할 수 있다 | 실습 4-2, 체크포인트 Q2 |
| O5 | 파라미터 탐색 전략(random, grid, Bayesian Optimization, Reinforcement Learning)의 차이와 trade-off를 설명할 수 있다 | 체크포인트 Q4 |
| O6 | AUTOGLITCH mock 캠페인을 실행하고 campaign summary를 해석할 수 있다 | 실습 4-4 |

---

## 2. 핵심 개념 테이블

### 2.1 Fault Injection 4대 방법 비교

| # | 방법 | 물리적 원리 | 장점 | 단점 | 비용 | PE204 적용 |
|---|------|-----------|------|------|------|-----------|
| 1 | **Voltage Glitch (crowbar)** | MOSFET(IRLML6344)으로 VCC를 GND에 순간 단락 -> CPU 내부 전압 강하 -> setup/hold time violation -> 레지스터/플래시 읽기 비트 에러 | 저비용 (RPi + MOSFET), 비침습적, 반복 가능 | 정밀도가 클럭/레이저보다 낮음, 전체 칩에 영향 (spatial selectivity 없음) | 낮음 (~$50) | **1차 공격 벡터.** RPi GPIO로 MOSFET 제어, VCC_T31 단락 |
| 2 | **Clock Glitch** | 외부 클럭을 조작하여 짧은 클럭 사이클 삽입 -> CPU가 명령을 잘못 래치 | 높은 시간 정밀도 (클럭 사이클 단위) | 외부 클럭 사용 칩에만 적용 가능, 내부 PLL 사용 시 불가 | 중간 | T31L은 내부 PLL 사용 가능성 높아 직접 적용 어려울 수 있음 |
| 3 | **EM Fault Injection (EMFI)** | 고출력 전자기 펄스를 칩 표면에 방사 -> 배선에 유도 전류 발생 -> 로직 오류 | 공간 선택성(spatial selectivity) 우수, 비접촉 | 고가 장비(ChipSHOUTER ~$500+), 위치 탐색 추가 | 높음 | 2차 대안. 전압 글리칭 실패 시 특정 모듈만 교란할 때 고려 |
| 4 | **Laser Fault Injection (LFI)** | 적외선 레이저를 칩 후면에 조사 -> 광전류 발생 -> 특정 트랜지스터 상태 변경 | 최고 정밀도 (단일 트랜지스터 수준), 높은 재현성 | 칩 후면 연마/개봉 필요, 극고가 장비 ($100K+) | 매우 높음 | 현 단계에서는 비현실적. 학술적 참고용 |

### 2.1.1 전압 글리치 구현 방식 비교

전압 글리치를 하드웨어로 구현하는 방식은 크게 세 가지로 나뉜다. 각 방식의 원리와 장단점, PE204 적용 여부는 다음과 같다.

| 방식 | 원리 | 장점 | 단점 | PE204 적용 |
|------|------|------|------|------------|
| Signal Generator | 프로그래머블 PSU/파형 생성기로 전압 제어 | 정밀한 전압 레벨 제어 | 비싸고 복잡, 별도 전원 buffer 필요 | 비용 과다 |
| Switching (MUX) | 정상 전압 ↔ 글리치 전압 멀티플렉서 전환 | 정확한 전압 제어 가능, 재현성 높음 | MUX의 on-resistance로 고전류 타깃 부적합, 회로 복잡 | 대안으로 고려 가능 |
| **Crowbar** | VCC를 GND로 순간 단락 (MOSFET) | **가장 단순, target prep 최소, 저비용** | 전압 레벨 제어 불가, ringing 발생 | **PE204에 선택** |

**PE204에서 crowbar를 선택한 이유**:
1. IRLML6344 MOSFET 하나로 회로 구현이 완결된다.
2. PCB 전원 분리가 불필요하다 — 타깃 보드의 디커플링 캡에 직접 연결할 수 있다.
3. Raspberry Pi GPIO 3.3V 출력으로 MOSFET gate를 직접 구동할 수 있다.

Reference: HHH Ch 5 pp.243-252.

### 2.2 전압 글리치 핵심 파라미터

| # | 파라미터 | 물리적 의미 | PE204 공략 관련성 |
|---|---------|-----------|------------------|
| 1 | **Width** | 크라우바 MOSFET ON 시간. VCC-GND 단락이 유지되는 기간. 짧으면 CPU에 충분한 영향을 미치지 못하고, 길면 CPU가 완전 리셋되거나 영구 손상 위험이 있다. | 핵심 탐색 파라미터. T31L의 코어 전압 응답 특성에 따라 최적 범위가 결정된다. |
| 2 | **Offset** | 트리거 이벤트(예: UART "Hit any key" 출력)로부터 글리치 주입까지의 시간 지연. | U-Boot checksum 검증 루틴의 실행 시점을 정확히 맞추기 위한 핵심 변수. |
| 3 | **Voltage** | 글리치 시 VCC 전압 강하 크기. 크라우바 방식에서는 MOSFET의 Rds(on)과 decoupling cap에 의해 결정된다. | 강하가 너무 작으면 효과 없음, 너무 크면 리셋. |
| 4 | **Repeat** | 동일 파라미터로 글리치를 연속 반복하는 횟수. 단일 글리치로 부족할 때 다중 글리치를 시도한다. | double/triple glitch로 복합 보안 검증 우회 시 사용. |
| 5 | **Ext_offset** | 외부 트리거 소스에 대한 추가 오프셋. 별도의 하드웨어 트리거(예: GPIO 변화, 특정 전압 레벨)가 있을 때 미세 조정에 사용한다. | PE204에서 UART 메시지 외의 추가 트리거 사용 시 활용. |
| 6 | **Success window** | width x offset 2D 공간에서 유효한 글리치 효과(instruction skip 등)가 나타나는 좁은 파라미터 영역. | 이 영역을 찾는 것이 AUTOGLITCH BO/RL 탐색의 목표. 일반적으로 전체 공간의 1% 미만. |

### 2.3 전압 글리치 파형 다이어그램

```
정상 동작:

  VCC ──────────────────────────────────────────── (3.3V 일정)


  GND ──────────────────────────────────────────── (0V)

         시간 →


전압 글리치 (crowbar):

  VCC ─────────┐         ┌──────────────────────── (정상 전압)
               │         │
               │         │  ← 복귀 (decoupling cap 충전)
               │         │
               └─────────┘  ← 강하 (MOSFET ON, VCC-GND 단락)

  GND ──────────────────────────────────────────── (0V)

               ←  width  →
       ← offset →
       (트리거로부터)


타이밍 관계:

  트리거     글리치         CPU 영향
  이벤트     시작           영역
    │         │             │
    ▼         ▼             ▼
    ├─offset──├──width──┤
    │         │         │
  UART       MOSFET    MOSFET
  메시지      ON        OFF
  출력
```

**물리적 동작 순서**:
1. 트리거 이벤트 감지 (예: UART에서 "Hit any key" 수신)
2. `offset` 시간만큼 대기
3. MOSFET gate를 HIGH로 설정 -> VCC가 GND에 단락 -> 전압 급강하
4. `width` 시간만큼 단락 유지
5. MOSFET gate를 LOW로 설정 -> 단락 해제 -> decoupling capacitor에 의해 전압 복귀
6. CPU가 글리치 영향을 받은 상태에서 다음 명령을 실행 (또는 skip)

---

## 3. AUTOGLITCH Fault Taxonomy

### 3.1 FaultClass (`src/types.py`)

AUTOGLITCH는 글리치 결과를 다음 7개 클래스로 분류한다:

| FaultClass | 값 | 설명 | 대표 증상 | 신호 점수 |
|------------|-----|------|----------|----------|
| `NORMAL` | auto() | 정상 동작. 글리치 효과 없음. | 기대한 출력과 동일 | 0.0 |
| `RESET` | auto() | 타깃 리셋 발생. 글리치가 너무 강했음을 의미. | 부트 메시지 재출력, 재연결 필요 | 0.1 |
| `CRASH` | auto() | 비정상 종료. 응답 없음 또는 타임아웃. | 시리얼 무응답, watchdog 트리거 | 0.3 |
| `INSTRUCTION_SKIP` | auto() | 명령어 건너뜀. 가장 유용한 fault class. | 특정 연산 결과 누락, 분기 무시 | 0.7 |
| `DATA_CORRUPTION` | auto() | 데이터 변조. 레지스터/메모리 값 변질. | 출력값이 기대와 불일치 | 0.6 |
| `AUTH_BYPASS` | auto() | 인증 우회. 최고 가치의 fault class. | 인증 없이 보호 영역 접근 성공 | 1.0 |
| `UNKNOWN` | auto() | 미분류. 위 카테고리에 해당하지 않음. | 비정상이지만 패턴 불명확 | 0.05 |

> **신호 점수(signal score)**: AUTOGLITCH 내부에서 BO/RL optimizer의 reward 계산에 사용되는 가중치. `AUTH_BYPASS`(1.0)가 가장 높고, `NORMAL`(0.0)이 가장 낮다. 점수 공식: `reward = base_reward + primitive_confidence * 0.5`, 최대 1.0.

### 3.2 ExploitPrimitiveType (`src/types.py`)

Fault를 공격에 활용할 수 있는 7가지 primitive로 매핑한다:

| ExploitPrimitiveType | 값 | 설명 | 연관 FaultClass | 활용 시나리오 |
|---------------------|-----|------|----------------|-------------|
| `CONTROL_FLOW_HIJACK` | auto() | 제어 흐름 탈취. PC(Program Counter)가 예상 외 코드 영역을 가리킴. | INSTRUCTION_SKIP | 임의 코드 실행으로 이어질 수 있는 PC 변조 |
| `AUTH_CHECK_BYPASS` | auto() | 인증/검증 체크 우회. 서명 검증, 패스워드 비교 등을 skip. | AUTH_BYPASS, INSTRUCTION_SKIP | **PE204 핵심 목표.** U-Boot checksum 검증 skip |
| `MEMORY_READ` | auto() | 임의 메모리 읽기. 비인가 데이터 노출. | DATA_CORRUPTION | 보호된 flash/RAM 영역의 데이터 추출 |
| `MEMORY_WRITE` | auto() | 임의 메모리 쓰기. 비인가 데이터 수정. | DATA_CORRUPTION | 설정 레지스터 변조, 보호 비트 해제 |
| `PRIVILEGE_ESCALATION` | auto() | 권한 상승. 제한된 모드에서 특권 모드로 전환. | AUTH_BYPASS | 사용자 모드에서 커널/수퍼바이저 모드 획득 |
| `CODE_EXECUTION` | auto() | 임의 코드 실행. 공격자 코드가 타깃에서 실행됨. | CONTROL_FLOW_HIJACK | 최종 exploit 단계. 커스텀 payload 실행 |
| `NONE` | auto() | exploit 불가. 정상 동작, 단순 리셋, 단순 crash. | NORMAL, RESET, CRASH | 탐색 관점에서 무의미한 결과 |

### 3.3 FaultClass -> ExploitPrimitive 매핑 관계

```
FaultClass                    ExploitPrimitiveType
──────────────────────────────────────────────────────────
NORMAL  ─────────────────────→  NONE
RESET   ─────────────────────→  NONE
CRASH   ─────────────────────→  NONE

INSTRUCTION_SKIP ─────┬──────→  AUTH_CHECK_BYPASS     (인증 관련 코드 skip 시)
                      ├──────→  CONTROL_FLOW_HIJACK   (분기문 skip 시)
                      └──────→  NONE                  (무의미한 skip 시)

DATA_CORRUPTION  ─────┬──────→  MEMORY_READ           (주소 관련 데이터 변조 시)
                      ├──────→  MEMORY_WRITE          (쓰기 가능 데이터 변조 시)
                      └──────→  NONE                  (일반 데이터 변조 시)

AUTH_BYPASS      ─────┬──────→  AUTH_CHECK_BYPASS     (완전 우회 확인 시)
                      └──────→  PRIVILEGE_ESCALATION  (부분 우회 시)

UNKNOWN  ─────────────────────→  NONE
```

**PE204 핵심 경로**: `INSTRUCTION_SKIP` -> `AUTH_CHECK_BYPASS`. U-Boot의 checksum 비교/분기 명령이 skip되어 검증을 통과하는 시나리오.

---

## 4. 글리치 파라미터 공간 (`configs/default.yaml`)

### 4.1 파라미터 범위

AUTOGLITCH의 기본 설정(`configs/default.yaml`)에서 정의된 파라미터 범위:

| 파라미터 | 최소값 | 최대값 | 단위/스텝 | 물리적 의미 |
|---------|--------|--------|----------|-----------|
| `width` | 0.0 | 50.0 | step 0.1 | 크라우바 ON 시간. 단위는 하드웨어 의존적 (ns 또는 scope clock 단위) |
| `offset` | 0.0 | 50.0 | step 0.1 | 트리거로부터의 지연 시간 |
| `voltage` | -1.0 | 1.0 | (연속) | 글리치 전압 레벨 (정규화). 하드웨어에서 실제 전압으로 변환 |
| `repeat` | 1 | 10 | 정수 | 글리치 반복 횟수 |
| `ext_offset` | 0.0 | 1000000.0 | step 1.0 | 외부 트리거 추가 오프셋 (us 단위) |

### 4.2 안전 제한 (Safety Limits)

| 안전 파라미터 | 값 | 의미 |
|-------------|-----|------|
| `width_max` | 50.0 | 이 이상의 width는 CPU 영구 손상 위험 |
| `voltage_abs_max` | 1.0 | 절대값 기준 최대 전압. 초과 시 자동 차단 |
| `repeat_max` | 10 | 연속 글리치 최대 횟수 |
| `ext_offset_max` | 1000000.0 | 외부 오프셋 상한 |
| `min_cooldown_s` | 0.0 | 글리치 간 최소 대기 시간 (초) |
| `auto_throttle` | true | 과열/과전류 감지 시 자동 속도 제한 |

### 4.3 옵티마이저 기본 설정

| 설정 | 값 | 의미 |
|------|-----|------|
| `optimizer.type` | `bayesian` | 기본 탐색 전략: Bayesian Optimization |
| `optimizer.bo.n_initial` | 50 | BO warm-up 단계의 랜덤 샘플 수 |
| `optimizer.bo.acquisition` | `ei` | Acquisition function: Expected Improvement |
| `optimizer.rl.algorithm` | `ppo` | RL 알고리즘: Proximal Policy Optimization |
| `optimizer.rl.learning_rate` | 0.0003 | RL 학습률 |
| `optimizer.rl.total_timesteps` | 20000 | RL 총 학습 스텝 |
| `experiment.max_trials` | 10000 | 캠페인 최대 시도 횟수 |
| `experiment.seed` | 42 | 재현성을 위한 랜덤 시드 |

---

## 5. 탐색 전략 비교

| 전략 | 원리 | 장점 | 단점 | AUTOGLITCH 지원 |
|------|------|------|------|----------------|
| **Random Search** | 유효 범위 내 균일 랜덤 샘플링 | 구현 단순, 편향 없음 | sample efficiency 최악 (대부분의 시도가 무의미) | `RandomSearchOptimizer` |
| **Grid Search** | 파라미터 축을 등간격 분할하여 모든 조합 시도 | 체계적 커버리지, 빈 영역 없음 | 차원 증가 시 기하급수적 폭발 (curse of dimensionality) | `GridSearchOptimizer` |
| **Bayesian Optimization (BO)** | Gaussian Process surrogate model로 목적 함수를 근사하고, acquisition function(EI/UCB)으로 유망 영역 우선 탐색 | sample efficiency 우수, 불확실한 영역 탐색(exploration)과 유망 영역 집중(exploitation) 균형 | GP가 고차원(>10D)에서 확장성 제한, 초기 warm-up 필요 | `BayesianOptimizer` (BoTorch/Ax) |
| **Reinforcement Learning (RL)** | MDP로 모델링. 이전 시도 결과를 state로, 파라미터 조정을 action으로, fault 품질을 reward로 학습 | 시퀀스 의존적 탐색 전략 학습, 장기적 보상 최적화 | 학습에 많은 데이터 필요, 수렴 불안정 가능 | `RLOptimizer` (SB3 PPO) |

**AUTOGLITCH의 BO-RL 협력 전략** (논문 Contribution C1):
1. **Phase 1 (Warm-up)**: BO가 `n_initial`(50)회 랜덤 샘플로 surrogate model을 초기 구축한다.
2. **Phase 2 (BO 주도 탐색)**: GP의 acquisition function이 유망 영역을 식별한다.
3. **Phase 3 (RL 미세 조정)**: BO가 식별한 유망 영역에서 RL agent가 fine-grained 파라미터 조정을 수행한다.
4. **피드백 루프**: Fault Classifier가 결과를 primitive로 분류하고, 이를 optimizer의 reward에 반영한다.

---

## 6. 필수 자료

### 6.1 교재 / 논문

| 자료 | 범위 | 비고 |
|------|------|------|
| [유료] **Hardware Hacking Handbook (HHH)** | Ch 9 전체 (pp.261--296) | 전압/클럭/EM/레이저 FI의 물리적 원리, crowbar 회로 설계, 글리치 파라미터의 물리적 의미를 체계적으로 다룬다. 이 모듈의 핵심 교재. |
| [무료] **O'Flynn, "Fault Injection using Crowbars on Embedded Systems"** (CHES 2016) | 전체 | eprint.iacr.org/2016/810. Crowbar 기반 전압 글리칭의 원리, 회로 설계, ChipWhisperer 구현을 상세히 다룬다. |
| [무료] **Bozzato et al., "Shaping the Glitch: Optimizing Voltage Fault Injection Attacks"** (TCHES 2019) | 전체 | 글리치 파형의 shape가 공격 성공률에 미치는 영향 분석. 파라미터 최적화의 학술적 배경. |
| [무료] **Murdock et al., "One Glitch to Rule Them All"** (2021) | 전체 | arxiv.org/abs/2108.04575. 단일 글리치로 복수 보안 기능 우회. |
| [무료] **Coppens et al., "u-Glitch"** (2023) | 전체 | arxiv.org/abs/2302.06932. 다중/정교 글리치 방향의 최신 연구. |

### 6.2 튜토리얼

| 자료 | 링크/위치 | 비고 |
|------|----------|------|
| [무료] **ChipWhisperer Voltage Glitch Tutorial: Fault 1-1** | chipwhisperer.readthedocs.io (Tutorials > Fault) | width vs offset sweep의 실제 히트맵. 하드웨어 없이 Jupyter notebook 결과를 읽는 것만으로도 파라미터 공간의 구조를 이해할 수 있다. |
| [무료] **ChipWhisperer Voltage Glitch Tutorial: Fault 1-2** | chipwhisperer.readthedocs.io (Tutorials > Fault) | AES 연산 대상 글리칭. Fault 1-1의 확장. |

### 6.3 프로젝트 내부 자료

| 자료 | 위치 | 비고 |
|------|------|------|
| [무료] **PAPER_SKELETON.md** | `paper/PAPER_SKELETON.md` | 논문 뼈대. Fault Taxonomy, Threat Model, 실험 설계의 학술적 프레이밍. Section VI의 Primitive Taxonomy 표가 특히 관련. |
| [무료] **RELATED_RESEARCH.md** | `docs/RELATED_RESEARCH.md` | 23+ 선행연구/도구 정리. ChipWhisperer, SECGlitcher, findus/PicoGlitcher 등의 위치와 AUTOGLITCH의 차별점. |
| [무료] **ARCHITECTURE.md** | `docs/ARCHITECTURE.md` | AUTOGLITCH 시스템 아키텍처. closed-loop 데이터 흐름, 모듈 간 인터페이스, 하드웨어 프레임워크 구조. |
| [무료] **src/types.py** | `src/types.py` | FaultClass, ExploitPrimitiveType, GlitchParameters, TrialResult, CampaignResult 등 핵심 데이터 타입 정의. |
| [무료] **configs/default.yaml** | `configs/default.yaml` | 글리치 파라미터 범위, 안전 제한, 옵티마이저 설정 기본값. |

---

## 7. 실습 과제

### 실습 4-1: AUTOGLITCH Fault Taxonomy 매핑

**시나리오**: `src/types.py`의 FaultClass와 ExploitPrimitiveType을 읽고, 양자 간의 매핑 관계를 표로 정리한다.

**수행 절차**:
1. `src/types.py`에서 `FaultClass` enum의 모든 멤버를 나열한다.
2. `ExploitPrimitiveType` enum의 모든 멤버를 나열한다.
3. `docs/ARCHITECTURE.md`의 Primitive Mapper 섹션을 참조하여 매핑 로직을 이해한다.
4. 매핑 표를 작성하고, 각 경로에 대해 "PE204에서 이 매핑이 발생하려면 어떤 조건이 필요한가"를 기술한다.

**예상 결과**:

| FaultClass | 가능한 ExploitPrimitiveType | PE204 발생 조건 |
|------------|----------------------------|----------------|
| INSTRUCTION_SKIP | AUTH_CHECK_BYPASS | U-Boot checksum CMP/BNE 명령 skip |
| INSTRUCTION_SKIP | CONTROL_FLOW_HIJACK | 임의 분기문 skip으로 비정상 코드 경로 진입 |
| DATA_CORRUPTION | MEMORY_READ | flash read 중 주소 비트 변조 -> 보호 영역 데이터 노출 |
| AUTH_BYPASS | AUTH_CHECK_BYPASS | 인증 루틴 전체가 우회됨 (완전 bypass) |
| AUTH_BYPASS | PRIVILEGE_ESCALATION | 부분 우회로 상위 권한 획득 |

**검증 방법**: (1) FaultClass 7개, ExploitPrimitiveType 7개가 모두 나열되어 있고, (2) INSTRUCTION_SKIP -> AUTH_CHECK_BYPASS 매핑이 PE204 맥락에서 구체적으로 설명되어 있으면 통과.

---

### 실습 4-2: 파라미터 공간 시각화

**시나리오**: `configs/default.yaml`의 `glitch.parameters` 섹션을 읽고, width x offset 2D 파라미터 공간 다이어그램을 작성한다.

**수행 절차**:
1. `configs/default.yaml`에서 각 파라미터의 min/max/step 값을 추출한다.
2. width(0--50) x offset(0--50) 2D 격자를 그린다.
3. 격자 위에 다음 영역을 표기한다:
   - **안전 영역**: width와 offset이 모두 안전 범위 내
   - **위험 영역**: width가 너무 커서 리셋/손상 위험
   - **예상 success window**: 유효한 글리치 효과가 나타날 것으로 예상되는 좁은 영역 (선행 연구 참조)
4. 나머지 3개 파라미터(voltage, repeat, ext_offset)에 대해 각각의 물리적 의미와 안전 범위를 기술한다.

**예상 결과**:

```
offset
50 ┌─────────────────────────────────────────┐
   │                                         │
   │              탐색 영역                   │
   │                                         │
   │         ┌───┐                            │
   │         │ S │ ← success window           │
   │         │   │   (좁은 밴드)              │
   │         └───┘                            │
   │                                         │
   │                                         │
 0 └─────────────────────────────────────────┘
   0              width                     50

   S = Success window (INSTRUCTION_SKIP/AUTH_BYPASS 발생 영역)
   전체 격자 = 500 x 500 = 250,000 포인트 (step 0.1 기준)
   Success window는 일반적으로 전체의 0.1--1%
```

**검증 방법**: (1) 5개 파라미터 모두의 범위가 `default.yaml`과 일치하고, (2) 각 파라미터의 물리적 의미가 설명되어 있으며, (3) safety limit과의 관계가 기술되어 있으면 통과.

---

### 실습 4-3: ChipWhisperer 튜토리얼 분석

**시나리오**: ChipWhisperer 공식 튜토리얼 "Fault 1-1: Introduction to Voltage Glitching"의 Jupyter notebook 결과를 읽고(하드웨어 없이) 분석한다.

**수행 절차**:
1. ChipWhisperer 문서에서 Fault 1-1 튜토리얼 페이지를 찾는다.
2. 튜토리얼의 width vs offset 히트맵(2D sweep 결과)을 분석한다.
3. 다음 질문에 답한다:
   - Success window의 위치는 어디인가? (width/offset 대략적 범위)
   - Success window의 크기는 전체 탐색 공간의 몇 %인가?
   - Reset 영역은 어디에 분포하는가?
   - Normal 영역과 Success 영역 사이에 어떤 패턴이 있는가?
4. 이 결과가 PE204 공략에 주는 시사점을 도출한다.

**예상 결과**: 분석 보고서에 다음이 포함되어야 한다:

| 분석 항목 | 내용 |
|----------|------|
| Success window 위치 | width: [범위], offset: [범위] (튜토리얼 결과 기반) |
| Success window 비율 | 전체 탐색 공간의 약 0.5--2% |
| Reset 영역 | width가 큰 영역에 집중 (강한 글리치 -> 리셋) |
| Normal-Success 경계 | 좁은 전이 영역 존재. 미세한 파라미터 차이가 결과를 결정 |
| PE204 시사점 | Random search로는 수천~수만 회 시도 필요. BO/RL의 guided search가 필수적 |

**검증 방법**: 히트맵의 각 영역(Normal, Success, Reset, Crash)을 올바르게 식별하고, success window의 위치/크기에 대한 정량적 설명이 있으면 통과.

---

### 실습 4-4: AUTOGLITCH Mock 캠페인 실행

**시나리오**: AUTOGLITCH 프레임워크의 mock 하드웨어 모드로 200-trial 캠페인을 실행하고, 결과를 해석한다.

**수행 절차**:
1. AUTOGLITCH 환경을 설정한다:
   ```bash
   cd /home/rootk1m/01_CYAI_Lab/01_Projects/03_Hardware
   source .venv/bin/activate
   ```
2. Mock 캠페인을 실행한다:
   ```bash
   python -m src.cli run --target stm32f3 --trials 200
   ```
3. Campaign summary 출력을 분석한다.
4. 다음 항목을 해석한다:
   - `fault_distribution`: 각 FaultClass의 발생 비율
   - `primitive_distribution`: 각 ExploitPrimitiveType의 발생 비율
   - `success_rate`: 유의미한 fault 비율 (NORMAL/RESET/UNKNOWN 제외)
   - `time_to_first_valid_fault`: 첫 유효 fault까지의 trial 수
   - `time_to_first_primitive`: 첫 exploit primitive 발견까지의 trial 수

**예상 결과**: Campaign summary에서 다음을 추출.

| 지표 | 예상 범위 | 해석 |
|------|----------|------|
| NORMAL 비율 | 40--60% | 대부분의 글리치는 효과 없음 (정상 동작) |
| RESET 비율 | 10--20% | 글리치가 너무 강한 경우 |
| CRASH 비율 | 5--15% | CPU hang/타임아웃 |
| INSTRUCTION_SKIP 비율 | 5--15% | 유의미한 fault. 이 중 일부가 exploit 가능 |
| DATA_CORRUPTION 비율 | 3--10% | 데이터 변질. primitive 매핑 가능 |
| AUTH_BYPASS 비율 | 0--5% | 최고 가치 결과. 드물게 발생 |
| success_rate | 15--40% | NORMAL/RESET/UNKNOWN 제외 비율 |
| time_to_first_primitive | 1--50 | mock 환경에서는 빠르게 발견 |

**검증 방법**: (1) 명령어가 성공적으로 실행되어 campaign summary가 출력되고, (2) fault_distribution의 각 class 비율을 물리적 의미와 연결하여 해석할 수 있으면 통과. 예: "RESET 비율이 높다 = width 범위를 줄여야 한다."

---

## 7-A. Countermeasure 인식

일부 SoC는 fault injection에 대한 방어 기능을 내장한다. 공격 전에 타깃의 대응 기법을 파악하면 탐색 전략을 조정할 수 있다.

| 대응 기법 | 원리 | FI 공격자 대응법 |
|-----------|------|-----------------|
| Double-check | 보안 연산을 2회 수행하고 결과 비교 | 2회 연속 글리치 (double fault) 또는 비교 명령 자체를 글리치 |
| Random delay | 보안 연산 전후에 랜덤 지연 삽입 | 탐색 범위(offset) 확대, 반복 시도 |
| 전압 센서 | VCC 이상 감지 시 리셋/경고 | 센서 반응 시간 이내의 짧은 글리치, 또는 센서 자체를 글리치 |
| Glitch detector | 전압/클럭 이상 감지 전용 회로 | 감지기 우회 (보통 고가 칩에만 존재) |

T31L (Ingenic, 저가 IoT SoC)에는 전용 glitch detector가 없을 가능성이 높다. 하지만 U-Boot의 checksum 재검증(double-check)은 존재할 수 있으므로, 캠페인에서 100% RESET이 계속되면 countermeasure 가능성도 고려해야 한다.

Reference: HHH Ch 14 "Countermeasures"

---

## 7-B. 고급 공격 참고: DFA (Differential Fault Analysis)

RSA-CRT 구현에서 단일 fault로 private key를 수학적으로 복구할 수 있다 (Bellcore attack). 정상 서명 s와 faulted 서명 s'에 대해 GCD(s-s', n)을 계산하면 소인수 분해가 가능하다. PE204에 직접 적용하지는 않지만, fault injection의 파괴력을 보여주는 대표적 예시이다.

Reference: HHH Ch 6 pp.293-310.

---

## 8. 체크포인트

### Q1: 크라우바(crowbar) 전압 글리칭의 물리적 동작을 단계별로 설명하라.

**A**:

1. **회로 구성**: N-channel MOSFET(예: IRLML6344)의 drain을 타깃 VCC에, source를 GND에 연결한다. Gate는 RPi GPIO 또는 글리치 제어기에 연결한다.

2. **트리거 대기**: 트리거 이벤트(UART 메시지, GPIO 변화 등)를 감지할 때까지 MOSFET은 OFF 상태이다. VCC는 정상 전압(예: 3.3V)을 유지한다.

3. **MOSFET ON**: 트리거 후 `offset` 시간이 경과하면 gate를 HIGH로 설정한다. MOSFET이 도통(turn on)하여 VCC가 GND에 저저항 경로로 단락된다.

4. **전압 강하**: VCC 전압이 급격히 강하한다. 이 순간 CPU 내부에서:
   - 로직 게이트의 입력 전압이 threshold 이하로 떨어진다.
   - 플립플롭의 setup/hold time 요구사항이 위반된다.
   - 결과적으로 레지스터에 잘못된 값이 래치되거나, 명령 fetch/decode가 실패한다.

5. **MOSFET OFF**: `width` 시간 후 gate를 LOW로 설정한다. 단락이 해제되고, decoupling capacitor와 전원 공급기에 의해 VCC가 정상 전압으로 복귀한다.

6. **결과 관측**: CPU가 글리치 영향을 받은 상태에서 다음 동작을 수행한다. 가능한 결과:
   - **NORMAL**: 영향 없음 (글리치 너무 약함)
   - **RESET**: CPU 완전 리셋 (글리치 너무 강함)
   - **INSTRUCTION_SKIP**: 특정 명령이 skip됨 (글리치가 적절)
   - **DATA_CORRUPTION**: 잘못된 데이터가 래치됨

---

### Q2: Width가 너무 길면 어떤 일이 발생하는가?

**A**: Width가 지나치게 길면 두 가지 심각한 결과가 발생한다:

1. **CPU 완전 리셋**: VCC가 오래 강하되면 CPU의 내부 Power-On Reset(POR) 회로가 작동하여 칩 전체가 리셋된다. FaultClass로는 `RESET`이다. 글리칭 관점에서 이는 무의미한 결과이다.

2. **영구 손상(permanent damage)**: 극단적인 경우, 장시간 VCC-GND 단락으로 MOSFET, 레귤레이터, 또는 SoC 자체에 과전류가 흘러 물리적 손상이 발생할 수 있다. AUTOGLITCH의 `safety.width_max: 50.0` 설정이 이를 방지한다.

따라서 width는 "충분히 짧아서 리셋을 일으키지 않으면서, CPU 내부에 bit error를 유발할 만큼 충분히 긴" 좁은 범위에 있어야 한다. 이 최적 범위가 곧 success window의 width 축 범위이다.

---

### Q3: AUTOGLITCH의 FaultClass 6+1개를 모두 나열하고, 각각의 의미를 한 문장으로 설명하라.

**A**:

1. **NORMAL**: 정상 동작. 글리치가 CPU에 영향을 미치지 않았다.
2. **RESET**: 타깃 리셋 발생. 글리치가 너무 강하여 POR이 트리거되었다.
3. **CRASH**: 비정상 종료. CPU가 hang되거나 타임아웃이 발생했다.
4. **INSTRUCTION_SKIP**: 명령어 건너뜀. CPU가 특정 명령을 실행하지 않고 다음 명령으로 넘어갔다.
5. **DATA_CORRUPTION**: 데이터 변조. 레지스터 또는 메모리의 값이 비트 에러로 변질되었다.
6. **AUTH_BYPASS**: 인증 우회. 인증/검증 루틴이 무력화되어 비인가 접근이 성공했다.
7. **UNKNOWN** (+1): 미분류. 비정상 동작이 관측되었으나 위 6개 카테고리에 해당하지 않는다.

---

### Q4: Random Search 대비 Bayesian Optimization의 장점은 무엇인가?

**A**: Bayesian Optimization(BO)의 핵심 장점은 **sample efficiency**이다:

1. **Surrogate model**: BO는 Gaussian Process(GP)로 목적 함수의 근사 모델을 구축한다. 이전 시도 결과를 모두 활용하여 "어느 파라미터 영역에서 좋은 결과가 나올 가능성이 높은지"를 예측한다.

2. **Acquisition function**: Expected Improvement(EI) 또는 Upper Confidence Bound(UCB)로 다음 시도 지점을 결정한다. 이때 exploitation(유망 영역 집중)과 exploration(불확실한 영역 탐색)을 자동으로 균형 잡는다.

3. **정량적 이점**: AUTOGLITCH 논문 스켈레톤에 따르면, BO는 random search 대비 10x--50x 적은 시도로 첫 성공 글리치를 달성할 수 있다(Time-to-First-Success 기준).

4. **Random search의 한계**: Random search는 이전 시도 결과를 전혀 활용하지 않는다. 250,000 포인트(width x offset, step 0.1)의 탐색 공간에서 0.5% 크기의 success window를 찾으려면 통계적으로 수백~수천 회 시도가 필요하다. BO는 surrogate model의 가이드로 이를 수십 회로 단축한다.

---

### Q5: Crowbar 방식의 장점과 단점은?

**A**:

**장점**:
- 회로가 단순하다. N-channel MOSFET 1개(IRLML6344)로 구현이 완결된다.
- Target preparation이 최소화된다. 전원 분리 없이 타깃 보드의 디커플링 캡에 직접 연결하면 된다.
- 저비용이다. 부품 단가가 수백 원 수준이며, RPi GPIO로 직접 구동 가능하다.

**단점**:
- 글리치 전압 레벨을 제어할 수 없다. 단락 시 VCC는 항상 GND(0V)로 강하된다. Switching(MUX) 방식처럼 중간 전압으로 글리치하는 것이 불가능하다.
- Ringing(오버슈트 스파이크)이 발생한다. MOSFET turn-off 시 배선 인덕턴스와 디커플링 캡의 공진으로 전압 스파이크가 나타날 수 있다.
- 정밀도가 Switching 방식보다 낮다. 전압 레벨 제어가 없어 파형 재현성이 떨어질 수 있다.

---

## 9. 예상 소요 시간

| 활동 | 시간 |
|------|------|
| HHH Ch 9 정독 | 4--5시간 |
| O'Flynn CHES 2016 논문 읽기 | 2--3시간 |
| Bozzato TCHES 2019 논문 읽기 | 2--3시간 |
| Murdock 2021 논문 읽기 | 1--2시간 |
| CW Fault 1-1, 1-2 튜토리얼 분석 | 2--3시간 |
| PAPER_SKELETON.md + ARCHITECTURE.md 정독 | 2--3시간 |
| 실습 4-1: Fault Taxonomy 매핑 | 2--3시간 |
| 실습 4-2: 파라미터 공간 시각화 | 2--3시간 |
| 실습 4-3: CW 튜토리얼 분석 | 2--3시간 |
| 실습 4-4: AUTOGLITCH mock 실행 | 2--3시간 |
| 체크포인트 자가 검증 | 1--2시간 |
| **합계** | **22--33시간 (2--3주, 주당 ~12시간 기준)** |

---

## 10. 스킵 조건

다음 조건을 **모두** 만족하면 이 모듈을 건너뛰고 [Module 05: 전압 글리칭 실전](05_voltage_glitching.md)으로 진행할 수 있다:

- [ ] Crowbar 전압 글리칭의 물리적 동작(MOSFET ON -> VCC 강하 -> setup/hold violation -> bit error)을 단계별로 설명할 수 있다
- [ ] Width, offset, voltage의 물리적 의미와 상호 관계를 안다
- [ ] FI 4대 방법(전압, 클럭, EM, 레이저)의 원리와 장단점을 비교할 수 있다
- [ ] Bayesian Optimization의 surrogate model과 acquisition function 개념을 안다
- [ ] AUTOGLITCH의 FaultClass 7개와 ExploitPrimitiveType 7개를 나열하고 매핑 관계를 설명할 수 있다

**단, 스킵하더라도 실습 4-4 (AUTOGLITCH mock 캠페인 실행)는 반드시 수행한다.** 프레임워크와의 첫 상호작용이므로, 후속 모듈에서 실장비 작업 전 반드시 mock 환경에 익숙해져야 한다.

---

## 11. 다음 모듈

[Module 05: 전압 글리칭 실전](05_voltage_glitching.md) -- RPi + MOSFET으로 PE204(T31L)에 대한 실제 voltage glitch 셋업을 구축하고, AUTOGLITCH로 첫 캠페인을 실행한다.
