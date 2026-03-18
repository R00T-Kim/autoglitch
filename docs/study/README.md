# Voltage Glitching 학습 로드맵

PE204 (Ingenic T31L, MIPS XBurst) IP 카메라 전압 글리칭 공략을 위한 체계적 학습 가이드.
Raspberry Pi + crowbar MOSFET 기반 voltage glitch injection을 최종 목표로 한다.

> 이 로드맵은 본 레포지토리의 AUTOGLITCH 프레임워크와 연계하여 설계되었다.
> 장비 목록은 `docs/HARDWARE_BOM.md`, 안전 정책은 `docs/SAFETY.md`를 함께 참고할 것.

---

## 전체 흐름도

```
                    (전자 기초 있으면 건너뛰기)
                           |
                           v
[01 전자 기초] ---> [02 디지털/MCU] ---> [03 HW 보안] ---> [04 FI 이론] ---> [05 V-Glitch 실전] ---> [06 PE204 공략]
                                            ^                                       |
                                            |                                       |
                                            +--- (HW 보안 경험 있으면 여기서 시작) ---+
                                                                                    |
                                                                    (FI 경험 있으면 여기서 시작)
```

건너뛰기 가능 구간:
- 전자 기초 + MCU 경험자: Module 01, 02 생략 가능 --> Module 03부터 시작
- HW 보안 경험자: Module 01~04 생략 가능 --> Module 05부터 시작
- FI 경험자: Module 01~05 생략 가능 --> Module 06부터 시작

---

## 총 예상 소요 시간

| 구분 | 파트타임 (주 10-15시간) | 풀타임 (주 30-40시간) |
|------|----------------------|---------------------|
| 전체 (Module 01~06) | 12-16주 | 6-8주 |
| Module 03부터 | 8-10주 | 4-5주 |
| Module 05부터 | 4-5주 | 2-3주 |
| Module 06만 | 2-3주 | 1-2주 |

### 모듈별 소요 시간

| 모듈 | 주제 | 파트타임 | 풀타임 | 비고 |
|------|------|---------|--------|------|
| Module 01 | 전자 기초 | 2주 | 1주 | 실습 포함 |
| Module 02 | 디지털/MCU/UART | 2주 | 1주 | PE204 UART bring-up 포함 |
| Module 03 | HW 보안 개요 | 1-2주 | 0.5-1주 | 읽기/시청 중심 |
| Module 04 | Fault Injection 이론 | 2-3주 | 1-1.5주 | 논문 읽기 포함 |
| Module 05 | Voltage Glitch 실전 | 3-4주 | 1.5-2주 | 회로 제작 + 실험 |
| Module 06 | PE204 공략 | 2-3주 | 1-2주 | 실전 글리칭 캠페인 |

---

## 수준별 시작점

| 현재 수준 | 시작 모듈 | 건너뛰는 모듈 | 예상 기간 (파트타임) | 전제 조건 |
|-----------|----------|-------------|---------------------|-----------|
| 전자 기초 없음 | Module 01 | 없음 | 12-16주 | 없음 |
| 전자 기초 + MCU 경험 | Module 03 | 01, 02 | 8-10주 | 오실로스코프/멀티미터 사용 가능, UART 이해 |
| HW 보안 경험 | Module 05 | 01~04 | 4-5주 | fault injection 개념 이해, 논문 읽기 가능 |
| FI 경험 | Module 06 | 01~05 | 2-3주 | voltage glitching 실전 경험, 회로 제작 가능 |

---

## PE204 공략 마일스톤

프로젝트 전체를 관통하는 5개 핵심 마일스톤. 각 마일스톤 달성 시점을 기록하여 진행률을 추적한다.

| 마일스톤 | 설명 | 관련 모듈 | 검증 기준 |
|----------|------|-----------|-----------|
| **M1** | UART 부트로그 완전 이해 | Module 02 | U-Boot/Linux 부트 시퀀스 각 단계를 설명할 수 있음 |
| **M2** | 글리칭 회로 제작 완료 | Module 05 | crowbar MOSFET 회로가 breadboard에서 동작, 오실로스코프로 글리치 펄스 관측 |
| **M3** | 오실로스코프에서 글리치 파형 관측 성공 | Module 05 | Rigol DS1054Z에서 VCC 드롭 파형을 캡처하고 width/depth 측정 가능 |
| **M4** | PE204에 첫 글리치 주입 및 반응 관측 | Module 06 | PE204 VCC에 글리치 주입 후 UART에서 비정상 출력(crash, reset, 오류 메시지) 관측 |
| **M5** | 의미 있는 fault primitive 확보 | Module 06 | instruction skip, boot bypass, 또는 shell 획득 등 exploit 가능한 결함 1건 이상 확인 |

---

## 장비 구매 타임라인

장비를 모듈 진행에 맞춰 단계적으로 구매하면 비용 부담을 분산할 수 있다.
상세 BOM은 [HARDWARE_BOM.md](../HARDWARE_BOM.md) 참고.

| 시점 | 필요 장비 | 관련 모듈 | 비고 |
|------|----------|-----------|------|
| 학습 시작 전 | Raspberry Pi 5 (8GB), USB-C PSU, Active Cooler, microSD | Module 01~ | bridge 호스트 겸 학습용 |
| Module 01 시작 | 멀티미터, 브레드보드, 점퍼선, 저항/LED 세트 | Module 01 | 전자 기초 실습용 |
| Module 02 시작 | USB-UART 어댑터 (또는 RPi Debug Probe) | Module 02 | PE204 UART 접근용. 이미 보유 시 생략 |
| Module 04 완료 시점 | **IRLML6344** (SOT-23 crowbar MOSFET) | Module 05 | 소형 crowbar 회로 제작용 |
| Module 04 완료 시점 | **IRLZ44N** (TO-220 power MOSFET) | Module 05 | 고전류 crowbar 경로용 |
| Module 05 시작 | **Rigol DS1054Z** 오실로스코프 | Module 05 | 글리치 파형 관측 필수 |
| Module 05 시작 | **KORAD KA3005D** DC 전원공급기 | Module 05 | 안정적/프로그래머블 VCC 공급 |
| Module 05 시작 | 소모품: 게이트 저항, 커패시터, grabber clip, BNC 케이블 | Module 05 | 회로 제작 및 프로빙 |
| Module 06 시작 | PE204 예비 본체 (선택) | Module 06 | 실험 중 벽돌 대비 |

---

## 모듈 목록

| 모듈 | 주제 | 소요 시간 | 선수 조건 | 설명 |
|------|------|----------|-----------|------|
| [Module 01](01_electronics.md) | 전자 기초 | 2주 | 없음 | 전압/전류/저항, MOSFET, 오실로스코프, 납땜 |
| [Module 02](02_digital_mcu.md) | 디지털/MCU/UART | 2주 | Module 01 | 디지털 논리, MCU 구조, UART/SPI/I2C, PE204 부트로그 |
| [Module 03](03_hw_security.md) | HW 보안 개요 | 1-2주 | Module 02 | 물리적 공격 분류, threat model, 방어 기법 개요 |
| [Module 04](04_fault_injection.md) | Fault Injection 이론 | 2-3주 | Module 03 | FI 원리, 결함 모델, 파라미터 공간, 탐색 전략 |
| [Module 05](05_voltage_glitch.md) | Voltage Glitch 실전 | 3-4주 | Module 04 | crowbar 회로 제작, 오실로스코프 관측, AUTOGLITCH 실행 |
| [Module 06](06_pe204_attack.md) | PE204 공략 | 2-3주 | Module 05 | T31L boot 분석, 글리치 포인트 식별, 캠페인 실행 |

---

## 모듈 상세

### Module 01: 전자 기초

**목표**: 전압, 전류, 저항의 관계를 이해하고, MOSFET의 스위칭 동작을 설명할 수 있다.
오실로스코프와 멀티미터를 사용하여 기본 측정을 수행할 수 있다.

**핵심 주제**:
- 옴의 법칙, 키르히호프 법칙
- MOSFET 동작 원리 (N-channel enhancement mode)
- IRLML6344 / IRLZ44N 데이터시트 읽기
- 멀티미터 사용법 (전압/전류/저항/연속성)
- 오실로스코프 기초 (Rigol DS1054Z: 프로브 보정, 트리거, 커서)
- 납땜 기초 (선택)

**참고 자료**: HW Hacking Handbook Ch 2, Ben Eater 비디오, EEVblog, Art of Electronics
(상세 목록: [references.md](references.md) Module 01 섹션)

**체크포인트**:
- [ ] 01-1: 옴의 법칙으로 LED 저항값을 계산하고 브레드보드에서 구현
- [ ] 01-2: MOSFET을 스위치로 사용하여 LED를 on/off (IRLML6344 또는 2N7000)
- [ ] 01-3: 멀티미터로 전압, 전류, 저항을 측정
- [ ] 01-4: 오실로스코프로 1kHz 구형파를 관측하고 주파수/진폭 측정
- [ ] 01-5: IRLML6344 데이터시트에서 V_GS(th), R_DS(on), 최대 정격을 읽고 기록

---

### Module 02: 디지털/MCU/UART

**목표**: MCU의 기본 구조를 이해하고, UART 프로토콜로 PE204와 통신할 수 있다.
PE204 부트로그를 캡처하고 각 단계를 식별할 수 있다.

**핵심 주제**:
- 디지털 논리 기초 (logic level, pull-up/pull-down)
- MCU 구조 (CPU, Flash, RAM, 클럭, 리셋)
- 통신 프로토콜: UART (baud rate, 8N1), SPI, I2C 개요
- Ingenic T31L SoC 개요 (MIPS XBurst, 클럭, 메모리 맵)
- PE204 UART 연결 및 부트로그 캡처
- U-Boot / Linux 부트 시퀀스 이해

**참고 자료**: HW Hacking Handbook Ch 3/5, George Hilliard Ingenic 블로그, T31L 데이터시트
(상세 목록: [references.md](references.md) Module 02 섹션)

**체크포인트**:
- [ ] 02-1: Raspberry Pi와 PE204를 UART로 연결 (TX/RX/GND)
- [ ] 02-2: `minicom` 또는 `picocom`으로 PE204 부트로그 캡처 성공
- [ ] 02-3: 부트로그에서 U-Boot 버전, 커널 로드 주소, root filesystem 마운트 지점 식별
- [ ] 02-4: 부트 시퀀스의 시간 구간별 역할을 문서화 (SPL -> U-Boot -> Kernel -> Init)
- [ ] 02-5: T31L의 클럭 주파수, VCC 레벨, 리셋 핀을 데이터시트에서 확인

---

### Module 03: HW 보안 개요

**목표**: 하드웨어 보안 공격의 전체 분류 체계를 이해하고,
fault injection이 어디에 위치하는지 설명할 수 있다.

**핵심 주제**:
- 물리적 공격 분류: invasive / semi-invasive / non-invasive
- Side-channel attack 개요 (power, EM, timing)
- Fault injection 개요 (voltage, clock, EM, laser)
- Threat model: attacker capability, goal, scope
- 방어 기법 개요 (glitch detector, redundancy, secure boot)
- ChipWhisperer 플랫폼 개요

**참고 자료**: HW Hacking Handbook Ch 1/9, Bar-El et al. 서베이, stacksmashing 비디오,
"Glitching for n00bs" (DEF CON), ChipWhisperer 튜토리얼 개요
(상세 목록: [references.md](references.md) Module 03 섹션)

**체크포인트**:
- [ ] 03-1: 물리적 공격 3분류(invasive/semi/non-invasive)를 각각 예시와 함께 설명
- [ ] 03-2: fault injection 4종(voltage/clock/EM/laser)의 원리와 장단점 비교표 작성
- [ ] 03-3: PE204에 적용 가능한 공격 벡터를 threat model로 정리
- [ ] 03-4: ChipWhisperer 튜토리얼 Fault 1-1, 1-2 문서를 읽고 핵심 개념 메모

---

### Module 04: Fault Injection 이론

**목표**: voltage fault injection의 물리적 원리와 파라미터 공간을 이해하고,
결함 모델(fault model)과 분류 체계(taxonomy)를 설명할 수 있다.

**핵심 주제**:
- Crowbar 원리: MOSFET을 이용한 VCC 순간 단락
- 글리치 파라미터: voltage drop, width, offset, ext_offset, repeat
- 결함 모델: bit-flip, instruction skip, data corruption, control-flow hijack
- Fault-to-Primitive taxonomy (6종): `paper/PAPER_SKELETON.md` Section VI 참고
  - P1: Instruction Skip
  - P2: Value Corruption
  - P3: Control-Flow Hijack
  - P4: Memory Disclosure
  - P5: Privilege Escalation
  - P6: Denial-of-Service
- 파라미터 탐색 전략: random, grid, Bayesian optimization, RL
- 선행연구 분석: `docs/RELATED_RESEARCH.md` 정독

**참고 자료**: HW Hacking Handbook Ch 9, O'Flynn "Crowbars", Bozzato et al.,
Timmers et al., Nedospasov et al., `docs/RELATED_RESEARCH.md`, `paper/PAPER_SKELETON.md`
(상세 목록: [references.md](references.md) Module 04 섹션)

**체크포인트**:
- [ ] 04-1: crowbar 회로의 동작 원리를 회로도와 함께 설명
- [ ] 04-2: 글리치 파라미터 5종(voltage, width, offset, ext_offset, repeat)의 역할과 상호작용 정리
- [ ] 04-3: fault-to-primitive 6종 분류를 각각의 observable signature와 함께 기술
- [ ] 04-4: `docs/RELATED_RESEARCH.md`를 읽고 AUTOGLITCH의 포지셔닝을 자기 말로 설명
- [ ] 04-5: Bozzato et al. "Shaping the Glitch" 논문의 핵심 기여 3가지를 요약

---

### Module 05: Voltage Glitch 실전

**목표**: 실제 crowbar 글리칭 회로를 제작하고, 오실로스코프에서 글리치 파형을 관측하며,
AUTOGLITCH 프레임워크를 실행하여 자동화된 글리칭 캠페인을 수행할 수 있다.

**핵심 주제**:
- Crowbar 회로 설계 및 제작
  - IRLML6344: logic-level gate, 소형 crowbar (SOT-23)
  - IRLZ44N: 고전류 경로 (TO-220), 방열판 고려
  - 게이트 저항, 풀다운 저항, decoupling capacitor 배치
- Raspberry Pi GPIO로 글리치 타이밍 제어
- KORAD KA3005D 전원공급기 설정 (전압/전류 제한, 프로그래머블 제어)
- Rigol DS1054Z 오실로스코프로 파형 관측
  - 트리거 설정 (edge trigger on VCC drop)
  - 글리치 width/depth 측정
  - 파형 캡처 및 저장
- 안전 절차: `docs/SAFETY.md` 참고
  - SafetyController 제한값 (width_min/max, voltage_abs_max)
  - RecoveryExecutor (retry, circuit breaker)
  - ESD 보호, 전류 제한 설정
- AUTOGLITCH 프레임워크 실행
  - `docs/REAL_HARDWARE_CHECKLIST.md` 따라 bring-up
  - `detect-hardware` -> `setup-hardware` -> `doctor-hardware` -> `hil-preflight` -> `run`
  - `docs/HARDWARE_BOM.md`의 BOM A (최소 실사용형)에 맞춰 구성

**참고 자료**: SECGlitcher Part 1, stm32f1-picopwner, `docs/HARDWARE_BOM.md`,
`docs/SAFETY.md`, `docs/REAL_HARDWARE_CHECKLIST.md`, Rigol/KORAD 매뉴얼
(상세 목록: [references.md](references.md) Module 05 섹션)

**체크포인트**:
- [ ] 05-1: IRLML6344 crowbar 회로를 브레드보드에 구성하고 사진 촬영
- [ ] 05-2: Raspberry Pi GPIO로 100ns~10us 범위의 펄스를 생성하고 오실로스코프에서 확인
- [ ] 05-3: KORAD KA3005D에서 전류 제한(current limit)을 설정하고 동작 확인
- [ ] 05-4: crowbar 동작 시 VCC 드롭 파형을 Rigol DS1054Z에서 캡처하고 width/depth 기록
- [ ] 05-5: STM32 NUCLEO 또는 유사 타깃에서 첫 글리치 실험 수행 (정상/crash/reset 분류)
- [ ] 05-6: AUTOGLITCH `hil-preflight` 통과 및 `run --trials 100` 실행 완료
- [ ] 05-7: `docs/SAFETY.md`의 안전 정책을 숙지하고 실험 전 체크리스트 작성

---

### Module 06: PE204 공략

**목표**: PE204 IP 카메라(Ingenic T31L)의 boot 과정을 분석하고,
voltage glitching으로 의미 있는 fault primitive를 확보한다.

**핵심 주제**:
- Ingenic T31L boot 시퀀스 상세 분석
  - Boot ROM -> SPL -> U-Boot -> Kernel -> rootfs
  - 각 단계의 보안 검증 포인트 식별
- 글리치 포인트 식별
  - UART 부트로그의 시간 마커를 기준으로 글리치 타이밍 window 결정
  - VCC 공급 경로 추적 (데이터시트 + PCB 분석)
  - decoupling capacitor 위치 확인 (제거/우회 가능성 평가)
- PE204 전용 글리칭 셋업
  - crowbar 주입점 결정 (T31L VCC core 또는 VCC I/O)
  - trigger 신호 생성 (UART 출력 기반 또는 GPIO 기반)
  - 안전 설정: 전류 제한, 리셋 경로, recovery 절차
- AUTOGLITCH 캠페인 실행
  - PE204용 타깃 프로파일 작성 (`configs/targets/pe204.yaml`)
  - 파라미터 공간 정의 (voltage, width, offset 범위)
  - 첫 100-trial 탐색 실행 및 결과 분석
  - 유망 영역 식별 후 정밀 탐색
- 결과 분석 및 primitive 분류
  - UART 출력 기반 fault classification
  - instruction skip, boot bypass, shell 획득 등 primitive 식별
  - artifact bundle 생성 및 보관

**참고 자료**: George Hilliard Ingenic 블로그, OpenIPC, T31L 데이터시트,
`paper/PAPER_SKELETON.md` (fault taxonomy), `docs/REAL_HARDWARE_CHECKLIST.md`
(상세 목록: [references.md](references.md) Module 06 섹션)

**체크포인트**:
- [ ] 06-1: T31L boot 시퀀스를 다이어그램으로 문서화 (각 단계의 시간, 검증 포인트 포함)
- [ ] 06-2: PE204 PCB에서 T31L VCC 공급 경로와 decoupling capacitor 위치 확인
- [ ] 06-3: PE204용 AUTOGLITCH 타깃 프로파일(`configs/targets/pe204.yaml`) 작성
- [ ] 06-4: 첫 글리치 주입 후 UART에서 비정상 출력 관측 (마일스톤 M4)
- [ ] 06-5: 100회 이상 trial 실행 후 결과를 fault class별로 분류
- [ ] 06-6: 의미 있는 fault primitive 1건 이상 확보 및 재현 확인 (마일스톤 M5)
- [ ] 06-7: 실험 결과를 artifact bundle로 보관 (config hash, 파형, 분류 결과)

---

## 글로벌 체크리스트

전체 모듈의 체크포인트를 통합한 마스터 체크리스트.
각 항목 옆의 `[Mxx]`는 해당 모듈 번호다.

### 전자 기초 (Module 01)
- [ ] LED 회로를 옴의 법칙으로 설계하고 구현 [M01]
- [ ] MOSFET 스위칭 회로를 브레드보드에서 동작 [M01]
- [ ] 멀티미터 기본 측정 수행 [M01]
- [ ] 오실로스코프로 구형파 관측 [M01]
- [ ] IRLML6344 데이터시트 핵심 사양 기록 [M01]

### 디지털/MCU/UART (Module 02)
- [ ] PE204 UART 연결 성공 [M02]
- [ ] 부트로그 캡처 완료 [M02]
- [ ] U-Boot/커널 부트 단계 식별 [M02]
- [ ] 부트 시퀀스 시간 구간 문서화 [M02]
- [ ] T31L 핵심 사양 (클럭, VCC, 리셋) 확인 [M02]

### HW 보안 개요 (Module 03)
- [ ] 물리적 공격 3분류 정리 [M03]
- [ ] FI 4종 비교표 작성 [M03]
- [ ] PE204 threat model 작성 [M03]
- [ ] ChipWhisperer 튜토리얼 핵심 개념 메모 [M03]

### Fault Injection 이론 (Module 04)
- [ ] Crowbar 원리 설명 [M04]
- [ ] 글리치 파라미터 5종 역할 정리 [M04]
- [ ] Fault-to-primitive 6종 분류 기술 [M04]
- [ ] AUTOGLITCH 포지셔닝 설명 [M04]
- [ ] "Shaping the Glitch" 핵심 기여 요약 [M04]

### Voltage Glitch 실전 (Module 05)
- [ ] Crowbar 회로 구성 및 사진 촬영 [M05]
- [ ] GPIO 펄스 생성 및 오실로스코프 확인 [M05]
- [ ] KORAD 전류 제한 설정 확인 [M05]
- [ ] VCC 드롭 파형 캡처 및 측정값 기록 [M05]
- [ ] 타깃에서 첫 글리치 실험 수행 [M05]
- [ ] AUTOGLITCH `hil-preflight` 통과 및 run 실행 [M05]
- [ ] 안전 정책 숙지 및 체크리스트 작성 [M05]
- [ ] 디커플링 캡 제거 후 정상 부팅 확인 (05)
- [ ] Ringing(오버슈트) 관찰 및 피크 전압 기록 (05)

### PE204 공략 (Module 06)
- [ ] Big-to-Small 검증: 50µs 글리치로 타깃 리셋 확인 (06)
- [ ] T31L boot 시퀀스 다이어그램 작성 [M06]
- [ ] VCC 경로 및 decoupling cap 위치 확인 [M06]
- [ ] PE204 타깃 프로파일 작성 [M06]
- [ ] 첫 글리치 주입 및 비정상 출력 관측 [M06]
- [ ] 100+ trial 결과 fault class 분류 [M06]
- [ ] Fault primitive 확보 및 재현 확인 [M06]
- [ ] Artifact bundle 보관 [M06]

---

## 관련 문서

| 문서 | 설명 |
|------|------|
| [참고 자료 통합](references.md) | 서적, 논문, 온라인 자료, 데이터시트 중앙 색인 |
| [HARDWARE_BOM.md](../HARDWARE_BOM.md) | 실장비 BOM (Pi용 최소형 / 연구실용) |
| [REAL_HARDWARE_CHECKLIST.md](../REAL_HARDWARE_CHECKLIST.md) | 실장비 연결 ~ RC 검증 체크리스트 |
| [SAFETY.md](../SAFETY.md) | SafetyController, RecoveryExecutor, 운영 정책 |
| [RELATED_RESEARCH.md](../RELATED_RESEARCH.md) | 선행연구 23편 정리, 포지셔닝 전략 |
| [ROADMAP.md](../ROADMAP.md) | 프로젝트 실행 로드맵 |
| [PAPER_SKELETON.md](../../paper/PAPER_SKELETON.md) | SCI 논문 뼈대, fault taxonomy, 참고문헌 26편 |
| [ARCHITECTURE.md](../ARCHITECTURE.md) | AUTOGLITCH 소프트웨어 아키텍처 |
| [CHIPWHISPERER_ADAPTER_PLAN.md](../CHIPWHISPERER_ADAPTER_PLAN.md) | ChipWhisperer adapter 통합 계획 |
