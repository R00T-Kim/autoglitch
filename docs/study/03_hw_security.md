# Module 03: 하드웨어 보안 개론

> **시리즈**: AUTOGLITCH Voltage Glitching Roadmap
> **대상 타깃**: PE204 (Ingenic T31L, MIPS XBurst)
> **예상 소요**: 1.5--2주
> **선수 조건**: Module 02 완료 (임베디드 시스템 기초)
> **환경**: Raspberry Pi + UART 접근 + AUTOGLITCH 프레임워크

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

| # | 목표 | 검증 방법 |
|---|------|----------|
| O1 | 하드웨어 공격 3대 카테고리(Side-Channel Analysis, Fault Injection, Invasive Attack)를 구분하고 각각의 대표 기법을 나열할 수 있다 | 체크포인트 Q1 |
| O2 | Secure Boot의 일반적 구현 구조(Root of Trust, 서명 체인, 검증 흐름)와 우회 벡터를 설명할 수 있다 | 체크포인트 Q2 |
| O3 | IoT 디바이스의 일반적 보안 약점(UART shell, 디버그 포트, 평문 펌웨어, 기본 인증 등)을 5개 이상 나열할 수 있다 | 실습 2 |
| O4 | JTAG/SWD 디버그 인터페이스의 동작 원리와 Readout Protection(RDP) 개념을 설명할 수 있다 | 체크포인트 Q3 연계 |
| O5 | PE204(Ingenic T31L)의 공격 표면을 체계적으로 분석하고 위협 모델을 작성할 수 있다 | 실습 1, 2 |

---

## 2. 핵심 개념 테이블

| # | 개념 | 설명 | PE204 공략 관련성 |
|---|------|------|------------------|
| 1 | **Side-Channel Analysis (SCA)** | 수동적 정보 관측 기법. 디바이스의 전력 소비, 전자파 방사, 타이밍 차이 등 부수적 물리 현상에서 비밀 정보(암호 키 등)를 추출한다. DPA(Differential Power Analysis), CPA(Correlation Power Analysis), timing attack이 대표적이다. | PE204에 대해 직접 적용하지는 않지만, 글리치 타이밍 결정 시 전력 트레이스 분석이 보조적으로 유용할 수 있다. |
| 2 | **Fault Injection (FI)** | 능동적 오류 유발 기법. 전압 강하(voltage glitch), 클럭 조작(clock glitch), 전자파 펄스(EMFI), 레이저 조사(laser FI) 등으로 CPU 동작에 의도적 오류를 발생시킨다. 결과적으로 instruction skip, bit flip, data corruption 등이 나타난다. | **PE204 핵심 공격 벡터.** U-Boot 서명 검증(checksum verification) 실행 시 전압 글리치로 분기 명령을 skip하여 Secure Boot를 우회하는 것이 1차 목표다. |
| 3 | **Invasive Attack** | 물리적 칩 개봉(decapping) 후 프로빙, 회로 수정, FIB(Focused Ion Beam) 편집 등을 수행하는 공격. 가장 강력하지만 장비 비용이 높고 비파괴적이지 않다. | PE204에서는 비침습적 접근(FI + UART)을 우선 시도하므로 현 단계에서는 불필요하다. FI 실패 시 대안으로 고려할 수 있다. |
| 4 | **Secure Boot** | 부팅 과정에서 각 단계의 코드(bootloader, kernel, rootfs)에 대해 서명 또는 해시를 검증하는 보안 체인. Root of Trust(RoT)에서 시작하여 Chain of Trust를 형성한다. 검증 실패 시 부팅 중단, 대체 이미지 로드, 또는 복구 모드 진입이 일반적이다. | **PE204의 핵심 방어 메커니즘.** Ingenic T31L의 U-Boot가 커널/rootfs 이미지의 checksum을 검증한다. 이 검증 루틴의 비교/분기 명령이 voltage glitch의 타깃이다. |
| 5 | **Debug Interface Protection** | JTAG(Joint Test Action Group) 또는 SWD(Serial Wire Debug) 포트의 접근을 제한하는 보호 메커니즘. 퓨즈 비트 설정, 패스워드 인증, 포트 비활성화 등이 사용된다. | PE204에서 디버그 포트가 비활성화되어 있을 경우, FI를 통해 보호 로직을 우회하여 재활성화할 수 있다. JTAG/SWD 재활성화는 firmware dump의 전제 조건이다. |
| 6 | **Readout Protection (RDP)** | 내부 플래시 메모리의 외부 읽기를 차단하는 보호 기능. 레벨별로 보호 강도가 다르다(예: STM32의 RDP Level 0/1/2). 디버그 접근, SRAM 부트, 외부 코드 실행 등 다양한 경로를 차단한다. | PE204(Ingenic T31L)의 구체적인 flash protection 메커니즘은 별도 조사가 필요하다. Readout protection이 활성화된 경우 voltage glitch로 보호 레지스터 값을 corrupt시켜 우회하는 시나리오가 가능하다. |
| 7 | **Attack Surface** | 공격자가 접근 가능한 모든 인터페이스와 기능의 총합. 물리적(핀, 포트, 테스트 패드), 논리적(프로토콜, 서비스), 환경적(전원, 클럭) 요소를 포함한다. | PE204의 공격 표면: UART 콘솔, SPI flash, VCC 레귤레이터 출력, 테스트 포인트, U-Boot CLI(autoboot interrupt), 네트워크 인터페이스 등. |

---

## 3. 필수 자료

### 3.1 교재 / 서적

| 자료 | 범위 | 비고 |
|------|------|------|
| [유료] **Hardware Hacking Handbook (HHH)** -- Jasper van Woudenberg, Colin O'Flynn | Ch 1 "Overview of Attacks" (pp.1--14): 하드웨어 공격 분류 체계 전체 조망 | 이 모듈의 이론적 뼈대. 3대 카테고리 분류와 각 기법의 장단점 비교에 집중한다. |
| [유료] **HHH** | Ch 9 "Fault Injection" (pp.261--296): 전압/클럭/EM/레이저 FI 원리, crowbar 회로, 글리치 파라미터 | Module 04에서 깊이 다루지만, 여기서 FI 개요를 먼저 읽어 전체 그림을 잡는다. |
| [유료] **HHH** | Ch 7 "Secure Boot and Firmware Security": Secure Boot 구현 패턴과 일반적 취약점 | Secure Boot 우회 벡터의 이론적 배경. PE204 U-Boot 공략 전 필수. |

### 3.2 온라인 자료 (무료)

| 자료 | 링크/위치 | 비고 |
|------|----------|------|
| [무료] **Riscure "Introduction to Hardware Security"** 슬라이드 | Riscure 공식 사이트 교육 자료 | SCA/FI/invasive 3대 카테고리를 시각적으로 정리. HHH 없이도 기초를 잡을 수 있다. |
| [무료] **Colin O'Flynn DEF CON / BlackHat 강연** | YouTube 검색: "Colin O'Flynn fault injection" | ChipWhisperer 제작자의 실전 FI 시연. 크라우바 회로, 글리치 파형, 성공/실패 판별을 라이브로 보여준다. |
| [무료] **LimitedResults 블로그 -- nRF52 APPROTECT Bypass** | limitedresults.com | nRF52의 Access Port Protection을 voltage glitch로 우회한 실전 사례. 글리치 타이밍 결정, HW 셋업, 성공 기준이 상세히 기술되어 있다. |
| [무료] **Raelize 블로그 -- ESP32 Secure Boot Bypass** | raelize.com | ESP32 Secure Boot V2를 전압 글리칭으로 우회한 사례. 듀얼코어 아키텍처에서의 FI 복잡성을 보여준다. |
| [무료] **RELATED_RESEARCH.md** | `docs/RELATED_RESEARCH.md` (본 repo 내) | AUTOGLITCH 관점에서 정리한 23+ 선행연구/도구. ChipWhisperer, SECGlitcher, findus/PicoGlitcher, 학술 논문 등 전체 랜드스케이프를 파악한다. |
| [무료] **Murdock et al., "One Glitch to Rule Them All" (2021)** | arxiv.org/abs/2108.04575 | 단일 글리치로 다수 보안 기능을 우회하는 기법. 글리치 하나의 파급 범위를 이해하는 데 핵심. |
| [무료] **Bhasin et al., "SoK: Automated FI Simulation Frameworks" (2024)** | eprint.iacr.org/2024/1944 | FI 자동화 프레임워크 전반의 현황을 정리한 Systematization of Knowledge 논문. |

### 3.3 참고 도구

| 도구 | 링크 | 비고 |
|------|------|------|
| [무료] **ChipWhisperer** | github.com/newaetech/chipwhisperer | 오픈소스 하드웨어 보안 연구 플랫폼. voltage/clock glitching + power analysis. |
| [무료] **SECGlitcher** | sec-consult.com/blog (SECGlitcher Part 1) | ChipWhisperer 위에 구축된 재현 가능한 STM32 voltage glitching 추상 레이어. |
| [무료] **findus / PicoGlitcher** | github.com/MKesenheimer/fault-injection-library | Raspberry Pi Pico 기반 저비용 FI 라이브러리. genetic algorithm 탐색 포함. |
| [무료] **stm32f1-picopwner** | github.com/CTXz/stm32f1-picopwner | Pi Pico로 STM32F1 RDP bypass를 구현한 프로젝트. |

---

## 4. 실습 과제

### 실습 3-1: PCB 공격 표면 분석

**시나리오**: PE204 보드의 PCB를 육안 및 멀티미터로 조사하여 물리적 공격 표면을 매핑한다.

**수행 절차**:
1. PE204 PCB의 고해상도 사진을 촬영한다 (상면/하면).
2. 주요 IC를 식별한다: Ingenic T31L SoC, SPI flash, DRAM, 전원 레귤레이터(LDO/DC-DC).
3. 멀티미터로 VCC rail을 추적한다: SoC core voltage 핀, I/O voltage 핀, flash VCC 핀.
4. 테스트 포인트, 미실장 패드, 커넥터 핀아웃을 기록한다.
5. UART TX/RX 핀의 위치와 전압 레벨을 확인한다.

**예상 결과**: 아래 항목이 표기된 annotated PCB 맵을 완성한다.

| 항목 | 식별 내용 |
|------|----------|
| SoC | Ingenic T31L 위치, 핀 배치 방향 |
| Flash | SPI flash 모델명, SoC 연결 핀 |
| RAM | DRAM 모델명, 용량 |
| 레귤레이터 | VCC_CORE 레귤레이터 위치, 입출력 전압 |
| VCC 핀 | SoC VCC_CORE 핀에 가장 가까운 접근 포인트(글리치 주입 후보) |
| UART | TX/RX/GND 핀 위치, 논리 레벨(3.3V/1.8V) |
| 테스트 포인트 | 미실장 패드의 위치 및 추정 용도 |

**검증 방법**: PCB 맵에 각 칩의 역할, VCC 핀 위치, 글리치 주입 후보 포인트가 명확하게 표기되어 있으면 통과.

---

### 실습 3-2: 위협 모델 작성

**시나리오**: PE204에 대해 "물리적 접근 + UART shell + 전원 제어(RPi GPIO)" 조건 하에서 체계적인 위협 모델을 작성한다.

**수행 절차**:
1. 공격자 능력(Attacker Capability)을 정의한다: 물리 접근, UART 연결, RPi를 통한 전압 제어, 오실로스코프(선택).
2. 공격 목표(Attacker Goal)를 정의한다: Secure Boot 우회, firmware 추출, root shell 획득.
3. 공격 벡터를 5개 이상 나열한다.
4. 각 벡터에 대해 (난이도, 필요 장비, 예상 성공률, 우선순위)를 평가한다.

**예상 결과**: 최소 5개 공격 벡터 식별.

| # | 공격 벡터 | 설명 | 난이도 | 우선순위 |
|---|----------|------|--------|---------|
| 1 | UART escape | 부팅 중 UART 콘솔에서 U-Boot CLI 진입 (autoboot interrupt) | 낮음 | P0 |
| 2 | U-Boot interrupt | U-Boot 프롬프트에서 환경 변수 조작 또는 메모리 읽기 | 낮음 | P0 |
| 3 | Voltage glitch on boot verification | U-Boot checksum 검증 시점에 전압 강하 → 검증 skip → 변조 이미지 부팅 | 중간 | P0 |
| 4 | SPI flash dump | SPI flash를 직접 읽어 firmware 추출 (clip 또는 desolder) | 낮음 | P1 |
| 5 | JTAG/debug re-enable via FI | 디버그 포트 비활성화 로직에 글리치 → 포트 재활성화 | 높음 | P2 |
| 6 | Glitch during runtime auth | 런타임 인증(로그인 등) 비교 루틴 글리칭 | 중간 | P1 |

**검증 방법**: (1) 공격자 능력/목표가 명확하게 정의되어 있고, (2) 공격 벡터가 5개 이상이며, (3) 각 벡터에 대한 난이도/우선순위 평가가 논리적이면 통과.

---

### 실습 3-3: 선행 사례 비교 분석

**시나리오**: `docs/RELATED_RESEARCH.md`에 수록된 선행 사례 중 SECGlitcher(STM32 대상)와 Raelize(ESP32 대상)를 비교 분석한다.

**수행 절차**:
1. SECGlitcher Part 1 블로그 글을 읽는다.
2. Raelize ESP32 Secure Boot bypass 블로그 글을 읽는다.
3. 각 사례에 대해 아래 3가지를 식별한다:
   - 글리치 타이밍 결정 방법: 어떻게 정확한 시점을 찾았는가?
   - HW 셋업: 어떤 장비를 어떻게 연결했는가?
   - 성공 판단 기준: 무엇을 관측하여 성공을 확인했는가?
4. 두 사례를 비교하여 PE204 공략에 적용할 수 있는 교훈을 도출한다.

**예상 결과**: 비교 분석 표.

| 분석 항목 | SECGlitcher (STM32) | Raelize (ESP32) | PE204 적용 교훈 |
|----------|--------------------|-----------------|--------------------|
| 글리치 타이밍 결정 | 전력 트레이스에서 flash read 시점 식별 + offset sweep | Secure Boot 검증 루틴 실행 시점을 UART 메시지 기준으로 추정 | PE204: UART "Hit any key" 또는 checksum 관련 메시지를 트리거로 사용 |
| HW 셋업 | ChipWhisperer + 디커플링 캡 제거 + 외부 전원 | 커스텀 글리치 보드 + ESP32 VCC 직결 | PE204: RPi GPIO + MOSFET(IRLML6344) + T31L VCC 직결 |
| 성공 판단 기준 | UART 출력에서 보호된 데이터 노출 확인 | 변조된 firmware 부팅 성공 (UART 로그로 확인) | PE204: U-Boot에서 checksum 검증 메시지 skip 또는 수정 이미지 부팅 확인 |

**검증 방법**: 각 사례에 대해 3가지 항목(타이밍 결정, HW 셋업, 성공 기준)이 구체적으로 식별되어 있고, PE204에 대한 적용 교훈이 도출되어 있으면 통과.

---

## 5. 체크포인트

### Q1: Fault Injection과 Side-Channel Analysis의 근본적 차이는 무엇인가?

**A**: Fault Injection(FI)은 **능동적(active)** 공격이다. 공격자가 디바이스에 물리적 교란(전압 강하, 클럭 조작, EM 펄스, 레이저)을 의도적으로 가하여 정상 동작을 방해하고, 그 결과 발생하는 오류(instruction skip, bit flip 등)를 이용한다. Side-Channel Analysis(SCA)는 **수동적(passive)** 공격이다. 디바이스의 정상 동작 중에 발생하는 부수적 물리 현상(전력 소비 패턴, 전자파 방사, 실행 시간 차이)을 관측하여 내부 비밀 정보를 추출한다. 디바이스의 동작 자체에는 개입하지 않는다.

핵심 구분: FI는 동작을 **깨뜨리고**, SCA는 동작을 **엿본다**.

---

### Q2: Secure Boot에서 서명 검증이 실패하면 일반적으로 어떤 일이 발생하는가?

**A**: 구현에 따라 다르지만 일반적인 대응은 다음과 같다:

1. **부팅 중단(halt)**: 검증 실패 시 부트 프로세스를 즉시 중단한다. 가장 보수적인 구현.
2. **대체 이미지 부팅(fallback)**: 백업 파티션의 정상 이미지로 전환하여 부팅을 시도한다.
3. **복구 모드 진입(recovery)**: 최소한의 복구 환경으로 진입하여 OTA 업데이트 등을 수행한다.
4. **에러 로그 기록 후 재시도**: 검증을 재시도하거나, 에러를 기록하고 제한된 모드로 동작한다.

PE204(Ingenic T31L)의 경우, U-Boot에서 커널 이미지의 checksum 검증이 실패하면 부팅을 중단하거나 U-Boot shell로 떨어진다. 이것이 FI의 동기가 된다: 검증 비교/분기 명령을 skip하면 변조된 이미지도 정상으로 통과시킬 수 있다.

---

### Q3: 전압 글리칭으로 Secure Boot를 우회하는 원리를 설명하라.

**A**: 전압 글리칭을 이용한 Secure Boot 우회의 핵심 원리:

1. **타이밍 식별**: Secure Boot의 서명/해시 검증은 특정 코드 영역에서 수행된다. 이 코드에는 반드시 "검증 결과를 확인하는 비교 명령(CMP)"과 "그 결과에 따라 분기하는 명령(BNE/BEQ 등)"이 존재한다.

2. **전압 강하 주입**: 해당 비교 또는 분기 명령이 CPU에서 실행되는 정확한 시점에 VCC 전압을 순간적으로 강하시킨다(수~수십 나노초).

3. **물리적 효과**: 전압 강하로 인해 CPU 내부의 레지스터/로직 게이트에서 setup/hold time violation이 발생한다. 이로 인해:
   - **Instruction skip**: 분기 명령 자체가 실행되지 않아 검증 실패 경로를 건너뛴다.
   - **Bit flip**: 비교 결과 플래그(예: zero flag)가 반전되어 실패가 성공으로 판정된다.

4. **결과**: CPU는 검증을 "통과"한 것으로 인식하고 변조/미검증 이미지로 정상 부팅을 진행한다.

PE204에서는 U-Boot의 checksum 비교 시점에 MOSFET(IRLML6344)으로 VCC_T31을 순간 단락시켜 이 효과를 노린다. AUTOGLITCH는 이 과정의 width(단락 시간)와 offset(트리거로부터의 지연)을 Bayesian Optimization으로 자동 탐색한다.

---

## 6. 예상 소요 시간

| 활동 | 시간 |
|------|------|
| HHH Ch 1 + Ch 9 개요 읽기 | 3--4시간 |
| Riscure 슬라이드 + O'Flynn 강연 시청 | 2--3시간 |
| LimitedResults + Raelize 블로그 정독 | 2--3시간 |
| RELATED_RESEARCH.md 전체 정독 | 1--2시간 |
| 실습 3-1: PCB 공격 표면 분석 | 3--4시간 |
| 실습 3-2: 위협 모델 작성 | 2--3시간 |
| 실습 3-3: 선행 사례 비교 분석 | 3--4시간 |
| 체크포인트 자가 검증 | 1시간 |
| **합계** | **17--24시간 (1.5--2주, 주당 ~12시간 기준)** |

---

## 7. 스킵 조건

다음 조건을 **모두** 만족하면 이 모듈을 건너뛰고 [Module 04: Fault Injection 이론](04_fault_injection.md)으로 진행할 수 있다:

- [ ] FI / SCA / Invasive Attack의 차이를 교재 없이 설명할 수 있다
- [ ] Secure Boot 서명 체인의 구조와 최소 2가지 우회 벡터를 나열할 수 있다
- [ ] 전압 글리칭으로 Secure Boot를 우회하는 물리적 원리(setup/hold time violation -> instruction skip)를 설명할 수 있다
- [ ] JTAG/SWD 디버그 포트와 Readout Protection 개념을 아는 상태이다
- [ ] IoT 디바이스의 일반적 보안 약점을 5개 이상 나열할 수 있다

위 체크리스트에서 하나라도 불확실한 항목이 있으면 이 모듈을 수행한다.

---

## 8. 다음 모듈

[Module 04: Fault Injection 이론](04_fault_injection.md) -- 전압 글리칭의 물리적 메커니즘, AUTOGLITCH Fault Taxonomy, 글리치 파라미터 공간, 탐색 전략을 학습한다.
