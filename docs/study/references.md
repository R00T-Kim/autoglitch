# 참고 자료 통합

PE204 (Ingenic T31L) voltage glitching 학습을 위한 참고 자료 중앙 색인.
각 자료에 난이도, 관련 모듈, 접근성을 표기하여 학습 순서 결정에 활용한다.

> 본 문서의 학술 논문 목록은 `docs/RELATED_RESEARCH.md`(23편)와 `paper/PAPER_SKELETON.md`(26편)의 전체 참고문헌을 통합하여 난이도별로 재구성한 것이다.

---

## 1. 서적

### 1.1 필수

**The Hardware Hacking Handbook** (Jasper van Woudenberg & Colin O'Flynn, No Starch Press, 2021)

voltage glitching 학습의 중심 교재. 아래 챕터가 로드맵 모듈과 직접 대응한다.

| 챕터 | 제목 | 관련 모듈 | 페이지(대략) | 핵심 내용 |
|------|------|-----------|-------------|-----------|
| Ch 1 | Overview of Attacks | Module 03 | pp.1-30 | 물리적 공격 분류 체계, threat model |
| Ch 2 | Electrical Engineering Basics | Module 01 | pp.31-70 | 전압/전류/저항, 오실로스코프 기초, 납땜 |
| Ch 3 | Identifying Components | Module 02 | pp.71-110 | PCB 분석, IC 식별, 데이터시트 읽기 |
| Ch 5 | Debugging Interfaces / UART | Module 02 | pp.111-128 | UART/JTAG/SWD 프로토콜, 핀 식별 |
| Ch 6 | Fault Injection Lab | Module 04 | pp.293-330 | DFA 실습, RSA-CRT 단일 fault 공격, ChipWhisperer 연동 |
| Ch 9 | Fault Injection Attacks | Module 03, 04 | pp.261-296 | crowbar 원리, glitch 파라미터, 실전 예제 |
| Ch 14 | Countermeasures | Module 04 | -- | FI 대응 기법 (double-check, random delay, 전압 센서, glitch detector) |
| Appendix A | Setting Up a Test Lab | Module 05 | -- | 장비 선택 가이드, 오실로스코프 요구사항, ESD 주의사항 |

### 1.2 권장

| 서적 | 저자 | 용도 | 관련 모듈 |
|------|------|------|-----------|
| The Art of Electronics (3rd ed.) | Horowitz & Hill | 전자 기초 참고서. MOSFET 동작 원리, 전원 설계 이해에 필수 | Module 01 |
| Practical IoT Hacking | Chantzis, Deirmentzoglou, et al. | IoT 보안 전반, firmware 추출, 네트워크 공격 | Module 02, 06 |
| The Firmware Handbook | Ganssle | 임베디드 펌웨어 구조 이해 | Module 02 |

---

## 2. 학술 논문 (난이도별)

논문은 `docs/RELATED_RESEARCH.md`와 `paper/PAPER_SKELETON.md`에서 참조된 전체 목록을 난이도 3단계로 재분류한 것이다.

### 2.1 입문 (fault injection 개념 잡기)

| # | 저자 | 제목 | 출처/연도 | 핵심 내용 | 관련 모듈 |
|---|------|------|-----------|-----------|-----------|
| 1 | Bar-El, H. et al. | "The Sorcerer's Apprentice Guide to Fault Attacks" | Proceedings of the IEEE, 2006 | FI 서베이. 결함 모델(bit-flip, instruction skip, data corruption) 전체 분류 | Module 03 |
| 2 | Barenghi, A. et al. | "Fault Injection Attacks on Cryptographic Devices: Theory, Practice, and Countermeasures" | Proceedings of the IEEE, 2012 | 암호 장치 대상 FI 공격 체계적 서베이 및 taxonomy | Module 03, 04 |
| 3 | O'Flynn, C. & Chen, Z. | "ChipWhisperer: An Open-Source Platform for Hardware Embedded Security Research" | COSADE 2014 | ChipWhisperer 플랫폼 설계, 오픈소스 HW 보안 연구 기반 | Module 03 |
| 4 | O'Flynn, C. | "Fault Injection using Crowbars on Embedded Systems" | CHES 2016 Workshop | crowbar MOSFET 원리, 전압 글리치 파형, 실전 회로 설계 | Module 04, 05 |
| 5 | Yuce, B., Schaumont, P., Witteman, M. | "Fault Attacks on Secure Embedded Software: Threats, Design, and Evaluation" | J. Hardware and Systems Security, 2018 | 임베디드 결함 공격 체계적 분류, 방어 설계 지침 | Module 03, 04 |

### 2.2 중급 (실전 글리칭 공격 이해)

| # | 저자 | 제목 | 출처/연도 | 핵심 내용 | 관련 모듈 |
|---|------|------|-----------|-----------|-----------|
| 6 | Timmers, N., Spruyt, A., Witteman, M. | "Controlling PC on ARM Using Fault Injection" | FDTC 2016 | ARM Cortex-M에서 PC 제어, instruction skip 분석 | Module 04, 05 |
| 7 | Bozzato, C., Focardi, R., Palmarini, F. | "Shaping the Glitch: Optimizing Voltage Fault Injection Attacks" | TCHES 2019 | 글리치 파형 shape 최적화, 파라미터 탐색 방법론 | Module 04, 05 |
| 8 | Nedospasov, D. et al. | "Glitch it if you can" | CARDIS 2013 | 실험 재현성, 자동화 탐색 공간 논의 | Module 04 |
| 9 | Trouchkine, T., Music, T., Music, B. | "Fault Injection Characterization on Modern CPUs" | USENIX Security 2021 | 최신 CPU 결함 특성화, 결함 모델 확장 | Module 04 |
| 10 | Endo, S. et al. | "A Configurable On-Chip Glitchy-Clock Generator for Fault Injection Experiments" | IEICE Trans. Fundamentals, 2012 | on-chip clock glitch 생성기 설계, 실험 자동화 | Module 04 |
| 11 | Riviere, L. et al. | "High Precision Fault Injections on the Instruction Cache of ARMv7-M Architectures" | HOST 2015 | ARM instruction-level 결함 모델, 정밀 주입 | Module 04, 05 |
| 12 | Gnad, D., Oboril, F., Tahoori, M. | "Voltage Drop-Based Fault Attacks on FPGAs Using Valid Bitstreams" | FPL 2017 | FPGA 원격 글리칭 자동화 | Module 04 |
| 13 | Selmke, B. et al. | "Precise Laser Fault Injections into 90nm and 45nm SRAM Cells" | CARDIS 2015 | 레이저 FI 정밀 제어 (참고용) | Module 04 |
| 14 | Nashimoto, S. et al. | "Bypassing Isolated Execution on RISC-V using Side-Channel-Assisted Fault-Injection and Its Countermeasure" | TCHES 2022 | RISC-V FI 자동화, side-channel 연계 | Module 04 |
| 15 | Menu, A. et al. | "Precise Spatio-Temporal Electromagnetic Fault Injection on CNN Accelerators" | CHES 2022 | EM FI 정밀 자동화, 공간-시간 탐색 | Module 04 |

### 2.3 고급 (최신 연구, 다중 결함, SoK)

| # | 저자 | 제목 | 출처/연도 | 핵심 내용 | 관련 모듈 |
|---|------|------|-----------|-----------|-----------|
| 16 | Murdock, K. et al. | "One Glitch to Rule Them All" | 2021 (arXiv:2108.04575) | Intel SGX voltage glitching, 고가치 타깃 공격 | Module 04 |
| 17 | Coppens, B. et al. | "mu-Glitch" | 2023 (arXiv:2302.06932) | 다중/정교 글리치, 복합 결함 주입 | Module 04 |
| 18 | Bhasin, S. et al. | "SoK: Automated Fault Injection Simulation Frameworks" | IACR ePrint 2024/1944 | FI 시뮬레이션 프레임워크 체계적 비교, 자동화 현황 | Module 04, 05 |

### 2.4 AI/ML + 보안 (AUTOGLITCH 방법론 배경)

| # | 저자 | 제목 | 출처/연도 | 핵심 내용 |
|---|------|------|-----------|-----------|
| 19 | Shahriari, B. et al. | "Taking the Human Out of the Loop: A Review of Bayesian Optimization" | Proceedings of IEEE, 2016 | BO 서베이, 방법론 기반 |
| 20 | Snoek, J., Larochelle, H., Adams, R. | "Practical Bayesian Optimization of Machine Learning Hyperparameters" | NeurIPS 2012 | GP 기반 BO 실용 방법론 |
| 21 | Schulman, J. et al. | "Proximal Policy Optimization Algorithms" | arXiv 2017 | PPO 알고리즘 |
| 22 | Haarnoja, T. et al. | "Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL with a Stochastic Actor" | ICML 2018 | SAC 알고리즘 |
| 23 | Picek, S. et al. | "The Curse of Class Imbalance and Conflicting Metrics with ML for Side-Channel Evaluations" | TCHES 2019 | ML 기반 부채널 분석, 클래스 불균형 |
| 24 | Maghrebi, H. et al. | "Breaking Cryptographic Implementations Using Deep Learning Techniques" | SPACE 2016 | DL 기반 SCA |
| 25 | Bottinger, K., Godefroid, P., Singh, R. | "Deep Reinforcement Fuzzing" | SPW 2018 | RL 기반 fuzzing |
| 26 | She, D. et al. | "NEUZZ: Efficient Fuzzing with Neural Program Smoothing" | IEEE S&P 2019 | 뉴럴 네트워크 기반 fuzzing |

### 2.5 논문 접근 팁

- 대부분의 논문은 Google Scholar에서 제목 검색으로 PDF를 찾을 수 있다.
- IACR ePrint (`https://eprint.iacr.org/`)는 암호학/HW 보안 논문 무료 아카이브다.
- arXiv 논문은 모두 무료 열람 가능하다.
- TCHES 논문은 `https://tches.iacr.org/`에서 무료 공개된다.

---

## 3. 온라인 자료 (무료)

### 3.1 비디오

#### 전자 기초 (Module 01)

| 제목 | 채널/발표자 | URL | 핵심 내용 |
|------|------------|-----|-----------|
| Digital Electronics 시리즈 | Ben Eater | https://www.youtube.com/c/BenEater | breadboard basics, 디지털 논리, UART 설명 |
| Multimeter Basics (#831) | EEVblog | https://www.youtube.com/watch?v=gh1n_ELmpFI | 멀티미터 사용법, 전압/전류/저항 측정 |
| Oscilloscope Tutorial | EEVblog | https://www.youtube.com/c/EEVblog | 오실로스코프 기초 조작 |

#### HW 보안 / Fault Injection (Module 03, 04, 05)

| 제목 | 채널/발표자 | URL | 핵심 내용 |
|------|------------|-----|-----------|
| STM32 voltage glitching | stacksmashing | https://www.youtube.com/watch?v=6Pf3pY3GxBM | STM32 전압 글리칭 실전 데모 |
| Hardware Hacking 강연 | Colin O'Flynn | https://www.youtube.com/results?search_query=colin+o%27flynn+hardware+hacking | ChipWhisperer, fault injection 원리 |
| "Glitching for n00bs" | DEF CON (stacksmashing) | https://www.youtube.com/results?search_query=glitching+for+noobs+defcon | FI 입문 발표, crowbar 회로 설명 |
| "wallet.fail" | 35C3 (Datko, Guillemet, Roth) | https://media.ccc.de/v/35c3-9563-wallet_fail | 하드웨어 지갑 글리칭 공격 실전 |
| "Chip.fail" | 36C3 (Timmers, Obermaier) | https://media.ccc.de/v/36c3-10642-chip_fail | 다양한 칩 대상 FI 공격 사례 |

### 3.2 블로그 / 튜토리얼

#### ChipWhisperer 공식 (Module 03, 04, 05)

| 자료 | URL | 핵심 내용 |
|------|-----|-----------|
| ChipWhisperer Tutorials 전체 | https://chipwhisperer.readthedocs.io/en/latest/tutorials.html | Jupyter notebook 기반 실습 |
| Fault 1-1: Clock Glitch Introduction | 위 URL 내 | clock glitch 기본 개념 |
| Fault 1-2: Voltage Glitch Introduction | 위 URL 내 | voltage glitch 기본 개념, crowbar |
| Scope API Reference | https://chipwhisperer.readthedocs.io/en/latest/scope-api.html | scope.glitch 파라미터 상세 |

#### 실전 글리칭 블로그 / 컨퍼런스 발표 (Module 04, 05, 06)

| 자료 | 저자/기관 | URL | 핵심 내용 |
|------|----------|-----|-----------|
| SECGlitcher Part 1 | SEC Consult | https://sec-consult.com/blog/detail/secglitcher-part-1-reproducible-voltage-glitching-on-stm32-microcontrollers/ | STM32 재현 가능한 voltage glitching, 보드 준비, 스크립트 |
| nRF52 APPROTECT Bypass | LimitedResults | https://limitedresults.com/2020/06/nrf52-debug-resurrection-approtect-bypass/ | nRF52 readback protection 우회 |
| ESP32 Secure Boot Bypass | Raelize | https://raelize.com/blog/espressif-esp32-bypassing-secure-boot-using-fault-injection/ | ESP32 Secure Boot V2 우회 |
| Ingenic SoC 분석 블로그 | George Hilliard | https://george-hilliard.com/ | Ingenic T20/T31 SoC 분석, boot 과정, 펌웨어 구조 |
| OpenIPC | OpenIPC Project | https://openipc.org/ | T31 대안 펌웨어, Ingenic SoC 지원 현황 |
| findus/PicoGlitcher docs | M. Kesenheimer | https://fault-injection-library.readthedocs.io/en/latest/ | 저가형 글리칭 라이브러리 문서 |
| "Breaking Code Read Protection on the NXP LPC-Family Microcontrollers" | Chris Gerlinsky (REcon Brussels 2017) | https://recon.cx/2017/brussels/resources/slides/RECON-BRX-2017-Breaking_CRP_on_NXP_LPC.pdf | MAX4619 아날로그 스위치 기반 voltage switching glitcher 설계; LPC 시리즈 code read protection 우회 실전 사례 |

### 3.3 GitHub 레포지토리

| 레포 | URL | 핵심 내용 | 관련 모듈 |
|------|-----|-----------|-----------|
| ChipWhisperer | https://github.com/newaetech/chipwhisperer | 오픈소스 HW 보안 플랫폼 | Module 03, 04, 05 |
| findus / PicoGlitcher | https://github.com/MKesenheimer/fault-injection-library | 저비용 Pico 기반 FI 라이브러리 | Module 04, 05 |
| stm32f1-picopwner | https://github.com/CTXz/stm32f1-picopwner | Pi Pico로 STM32F1 RDP bypass | Module 05 |
| FaultyCat | https://github.com/ElectronicCats/faultycat | 저비용 EMFI/voltage glitch 도구 | Module 05 |
| chipshouter-picoemp | https://github.com/newaetech/chipshouter-picoemp | 오픈소스 EMFI 실험 도구 | Module 04, 05 |
| C8051F34x_Glitch | https://github.com/debug-silicon/C8051F34x_Glitch | 디버그 프로토콜 분석 + CW 글리칭 | Module 05 |
| chipwhisperer-target-cw308t | https://github.com/newaetech/chipwhisperer-target-cw308t | CW308 UFO baseboard 타깃 보드 모음 | Module 03 |
| AUTOGLITCH (본 레포) | (현재 레포지토리) | 자율 closed-loop FI 프레임워크 | Module 05, 06 |
| Glitchsink (Samy Kamkar) | https://github.com/samyk/glitchsink | 저비용 voltage glitcher 참고 설계 | Module 04, 05 |

---

## 4. 본 레포지토리 내부 문서

| 문서 경로 | 설명 | 관련 모듈 |
|-----------|------|-----------|
| `docs/RELATED_RESEARCH.md` | 선행연구 23편 정리, 포지셔닝 전략 | Module 03, 04 |
| `paper/PAPER_SKELETON.md` | SCI 논문 뼈대, 참고문헌 26편, fault taxonomy | Module 04 |
| `docs/HARDWARE_BOM.md` | 실장비 BOM (Pi용 최소형 / 연구실용) | Module 01, 05 |
| `docs/REAL_HARDWARE_CHECKLIST.md` | 실장비 연결 후 첫 실행 ~ RC 검증 체크리스트 | Module 05, 06 |
| `docs/SAFETY.md` | SafetyController, RecoveryExecutor, 운영 정책 | Module 05, 06 |
| `docs/RUNBOOK.md` | 운영 절차서 | Module 05, 06 |
| `docs/ARCHITECTURE.md` | 소프트웨어 아키텍처 설명 | Module 05 |
| `docs/ROADMAP.md` | 프로젝트 실행 로드맵 | 전체 |
| `docs/CHIPWHISPERER_ADAPTER_PLAN.md` | ChipWhisperer adapter 통합 계획 | Module 05 |
| `docs/BENCHMARK_SCHEMA.md` | 벤치마크 스키마 정의 | Module 05 |
| `docs/ARTIFACT_BUNDLE_SCHEMA.md` | artifact bundle 스키마 | Module 05 |
| `docs/PLUGIN_SDK.md` | 플러그인 SDK 문서 | Module 05 |
| `docs/RESEARCH_POSITIONING.md` | 연구 포지셔닝 전략 | Module 04 |
| `configs/targets/stm32f3.yaml` | STM32F303 타깃 설정 예시 | Module 05 |
| `configs/hardware_profiles/*.yaml` | 하드웨어 프로파일 설정 | Module 05 |
| `configs/policy/default_policy.yaml` | 기본 안전 정책 | Module 05 |

---

## 5. 데이터시트

PE204 프로젝트에 직접 필요한 데이터시트 목록. 구매 전 반드시 확인할 것.

| 부품 | 용도 | 데이터시트 검색 키워드 | 관련 모듈 |
|------|------|----------------------|-----------|
| **IRLML6344TRPbF** | Crowbar low-side MOSFET (SOT-23). V_GS(th) ~1.0V, R_DS(on) ~29mOhm, logic-level gate | `IRLML6344 datasheet Infineon` | Module 05 |
| **IRLZ44N** | High-current crowbar MOSFET (TO-220). V_GS(th) ~2.0V, R_DS(on) ~22mOhm, 47A | `IRLZ44N datasheet Infineon` | Module 05 |
| **Ingenic T31L** | PE204 IP 카메라 SoC. MIPS XBurst 1.0GHz, Linux 지원 | `Ingenic T31 datasheet` / George Hilliard 블로그 참고 | Module 02, 06 |
| **Rigol DS1054Z** | 4채널 50MHz 오실로스코프. 12Mpts 메모리, 1GSa/s | `Rigol DS1054Z datasheet` | Module 01, 05 |
| **KORAD KA3005D** | 프로그래머블 DC 전원공급기. 0-30V/0-5A, RS232/USB 제어 | `KORAD KA3005D manual` | Module 01, 05 |

### 데이터시트 읽기 가이드

처음 데이터시트를 읽는다면 다음 순서를 권장한다:

1. **1페이지 요약** -- 부품 용도, 핵심 사양 파악
2. **Absolute Maximum Ratings** -- 초과하면 부품이 파괴되는 한계값
3. **Electrical Characteristics** -- 실제 동작 조건 (V_GS(th), R_DS(on) 등)
4. **Typical Application Circuit** -- 제조사 권장 회로
5. **Package/Pin Configuration** -- 핀 배치, 패키지 형상

---

## 6. 자료 접근성 매트릭스

| 자료 | 무료/유료 | 언어 | 난이도 | 필수/권장 | 관련 모듈 |
|------|----------|------|--------|----------|-----------|
| The Hardware Hacking Handbook | 유료 | 영어 | 입문~중급 | 필수 | 01, 02, 03, 04 |
| The Art of Electronics | 유료 | 영어 | 입문~고급 | 권장 | 01 |
| Practical IoT Hacking | 유료 | 영어 | 입문~중급 | 권장 | 02, 06 |
| Bar-El et al. (FI 서베이) | 무료 | 영어 | 입문 | 필수 | 03 |
| O'Flynn "Crowbars" (CHES 2016) | 무료 | 영어 | 입문 | 필수 | 04, 05 |
| Bozzato et al. "Shaping the Glitch" | 무료 (TCHES) | 영어 | 중급 | 필수 | 04, 05 |
| Timmers et al. "Controlling PC on ARM" | 무료 | 영어 | 중급 | 필수 | 04, 05 |
| Murdock et al. "One Glitch to Rule Them All" | 무료 (arXiv) | 영어 | 고급 | 권장 | 04 |
| Coppens et al. "mu-Glitch" | 무료 (arXiv) | 영어 | 고급 | 권장 | 04 |
| Bhasin et al. SoK (2024) | 무료 (ePrint) | 영어 | 고급 | 권장 | 04, 05 |
| Ben Eater 비디오 | 무료 | 영어 | 입문 | 필수 | 01 |
| EEVblog 비디오 | 무료 | 영어 | 입문 | 권장 | 01 |
| stacksmashing STM32 글리칭 | 무료 | 영어 | 입문 | 필수 | 03, 05 |
| "Glitching for n00bs" (DEF CON) | 무료 | 영어 | 입문 | 필수 | 03, 04 |
| "wallet.fail" (35C3) | 무료 | 영어 | 중급 | 권장 | 04 |
| ChipWhisperer 튜토리얼 | 무료 | 영어 | 입문~중급 | 필수 | 03, 04, 05 |
| SECGlitcher Part 1 | 무료 | 영어 | 중급 | 필수 | 04, 05 |
| LimitedResults (nRF52) | 무료 | 영어 | 중급 | 권장 | 04, 05 |
| Raelize (ESP32) | 무료 | 영어 | 중급 | 권장 | 04, 05 |
| George Hilliard Ingenic 블로그 | 무료 | 영어 | 중급 | 필수 | 02, 06 |
| OpenIPC | 무료 | 영어 | 중급 | 권장 | 06 |
| findus/PicoGlitcher docs | 무료 | 영어 | 중급 | 권장 | 04, 05 |
| IRLML6344 데이터시트 | 무료 | 영어 | 입문 | 필수 | 05 |
| IRLZ44N 데이터시트 | 무료 | 영어 | 입문 | 필수 | 05 |
| Ingenic T31L 데이터시트 | 제한적 | 영어/중국어 | 중급 | 필수 | 02, 06 |
| Rigol DS1054Z 데이터시트 | 무료 | 영어 | 입문 | 필수 | 01, 05 |
| KORAD KA3005D 매뉴얼 | 무료 | 영어 | 입문 | 필수 | 01, 05 |
| 본 레포 내부 문서 | 무료 | 한국어/영어 | 중급 | 필수 | 05, 06 |
| HHH Ch 6 "Fault Injection Lab" | 유료 | 영어 | 중급 | 권장 | 04 |
| HHH Ch 14 "Countermeasures" | 유료 | 영어 | 중급 | 권장 | 04 |
| HHH Appendix A "Setting Up a Test Lab" | 유료 | 영어 | 입문 | 권장 | 05 |
| Gerlinsky "Breaking CRP on NXP LPC" (REcon 2017) | 무료 | 영어 | 중급 | 권장 | 04, 05 |
| Kamkar "Glitchsink" (GitHub) | 무료 | 영어 | 입문~중급 | 권장 | 04, 05 |

---

## 7. 자료 활용 순서 권장안

학습 모듈 진행에 따라 아래 순서로 자료를 소비하면 효율적이다.

### Module 01 (전자 기초)
1. Ben Eater 비디오 (breadboard, 디지털 논리)
2. EEVblog Multimeter/Oscilloscope 비디오
3. HW Hacking Handbook Ch 2
4. IRLML6344, IRLZ44N 데이터시트 (MOSFET 섹션만)

### Module 02 (디지털/MCU/UART)
1. HW Hacking Handbook Ch 3, Ch 5
2. George Hilliard Ingenic 블로그
3. Ingenic T31L 데이터시트

### Module 03 (HW 보안 개요)
1. HW Hacking Handbook Ch 1
2. Bar-El et al. 서베이 논문
3. stacksmashing STM32 글리칭 비디오
4. "Glitching for n00bs" (DEF CON)
5. ChipWhisperer 튜토리얼 (개요 부분)

### Module 04 (Fault Injection 이론)
1. HW Hacking Handbook Ch 9
2. O'Flynn "Crowbars" 논문
3. Bozzato et al. "Shaping the Glitch"
4. Timmers et al. "Controlling PC on ARM"
5. `docs/RELATED_RESEARCH.md` 정독

### Module 05 (Voltage Glitch 실전)
1. SECGlitcher Part 1 블로그
2. stm32f1-picopwner README
3. `docs/HARDWARE_BOM.md`, `docs/SAFETY.md`
4. `docs/REAL_HARDWARE_CHECKLIST.md`
5. Rigol DS1054Z, KORAD KA3005D 매뉴얼

### Module 06 (PE204 공략)
1. George Hilliard Ingenic 블로그 (T31 관련 글 전체)
2. OpenIPC 문서
3. Ingenic T31L 데이터시트
4. `paper/PAPER_SKELETON.md` (fault taxonomy 참고)
5. Murdock et al., Coppens et al. (고급 기법 참고)
