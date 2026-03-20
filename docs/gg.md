# 하드웨어 공격 기법 총정리 (v3 — Final)

> 하드웨어 보안 공격을 **침습도(invasiveness)** 및 **공격 계층** 기준으로 분류하고, 각 기법의 원리·결함 메커니즘·대표 사례·방어책·연구 도구를 정리한 문서.
>
> 작성 기준: 2026-03-20 / 근호 연구 컨텍스트(AUTOGLITCH, fault injection, anti-tamper bypass, automotive security) 반영
>
> **v3 변경사항(v2 대비):** 중요 누락 3건(SCA+FI 결합 공격, 센서 스푸핑/아날로그 인젝션, HW FI→SW 보안 분석 방법론), 경미 5건(분기 반전/instruction skip 관계 명확화, BBI 분류 논쟁, Flip Feng Shui KSM 전제, §6 범위 한정, ECCploit 추가), 개선 4건(EMFI 공간 맵핑, DFA 수학적 뼈대, DMA 방어 우회 연구, 참고문헌 포맷 통일) 반영. v3 최종 교정: DFA 라운드 번호 명확화, Screaming Channels 복원, TLS/EOFM 관찰 기법 추가, 침습 공격 현대 공정 맥락 보완, 컴파일러 최적화 경고 추가, 읽기 가이드 추가, 누락 참고문헌(Xu et al. 2015, Camurati et al. 2018) 보충.
>
> **읽기 가이드:**
> - **입문자:** §1(분류 체계) → §2(비침습) → §5(보드/시스템) 순서로 읽으면 난이도 순 진입.
> - **AUTOGLITCH 연구자:** §2.2(결함 주입) → §7(분석 방법론) → §8(AUTOGLITCH 연결점)이 핵심 경로.
> - **마이크로아키텍처 관심:** §6을 독립적으로 읽어도 무방. 물리 공격과는 별개 축.
> - **빠른 참조:** §8의 관계도 트리에서 관심 기법을 찾고 해당 섹션으로 점프.

---

## 목차

1. [분류 체계 개요](#1-분류-체계-개요)
2. [비침습(Non-Invasive) 물리 공격](#2-비침습non-invasive-물리-공격)
   - 2.1 사이드채널 공격 (Side-Channel Attacks)
   - 2.2 결함 주입 공격 (Fault Injection Attacks)
3. [반침습(Semi-Invasive) 공격](#3-반침습semi-invasive-공격)
   - 3.1 광학 결함 주입 (Optical Fault Injection)
   - 3.2 광학 관찰 (Optical Emission / Probing)
   - 3.3 후면 분석 (Backside Analysis)
   - 3.4 Body Biasing Injection (BBI)
4. [침습(Invasive) 공격](#4-침습invasive-공격)
   - 4.1 마이크로프로빙 (Microprobing)
   - 4.2 FIB (Focused Ion Beam) 공격
   - 4.3 역공학 (Reverse Engineering / Deprocessing)
   - 4.4 칩 변조 / 하드웨어 트로이목마
   - 4.5 IC 위조 / 재마킹 (Counterfeiting)
5. [보드/시스템 수준 공격](#5-보드시스템-수준-공격)
   - 5.1 디버그 인터페이스 악용
   - 5.2 Pin2Pwn / 플래시 글리칭
   - 5.3 버스 스니핑/인젝션
   - 5.4 DMA 공격 (Direct Memory Access Attack)
   - 5.5 콜드부트 공격
   - 5.6 BadUSB / 악성 주변장치
   - 5.7 센서 스푸핑 / 아날로그 인젝션
   - 5.8 Evil Maid / 공급망 공격
6. [마이크로아키텍처 / 설계 수준 공격](#6-마이크로아키텍처--설계-수준-공격)
   - 6.1 캐시 사이드채널
   - 6.2 Spectre 계열
   - 6.3 Meltdown 계열
   - 6.4 Transient Execution 기타
   - 6.5 DRAM 기반 공격 (Rowhammer)
   - 6.6 소프트웨어 트리거 하드웨어 결함
   - 6.7 TrustZone / SGX / TEE 공격
   - 6.8 FPGA / Bitstream 공격
   - 6.9 PUF 공격
   - 6.10 Covert Channel (은닉 채널)
7. [분석 방법론 (공격 수단과 결합되는 분석 기법)](#7-분석-방법론)
   - 7.1 차분 결함 분석 (DFA)
   - 7.2 SIFA / FTA / 기타 결함 분석
   - 7.3 SCA + FI 결합 공격
   - 7.4 HW Fault Injection → SW 보안 분석 연결
8. [기법 간 관계도 및 AUTOGLITCH 연결점](#8-기법-간-관계도-및-autoglitch-연결점)
9. [참고문헌 및 추천 자료](#9-참고문헌-및-추천-자료)

---

## 1. 분류 체계 개요

하드웨어 공격은 두 가지 독립 축으로 분류한다.

### 축 1: 침습도 (물리적 접근 수준)

**비침습(Non-Invasive):** 칩 패키지를 열지 않고, 외부 핀/포트/전력선/전자기장을 통해 관찰하거나 교란하는 공격. 장비 비용이 낮고 반복이 쉬움. 전력 분석, 전자기 분석, 전압/클럭 글리칭 등이 대표적.

**반침습(Semi-Invasive):** 칩 패키지를 열지만(decap), 패시베이션 층은 유지하여 내부 배선에 직접 접촉하지 않는 공격. 레이저 결함 주입, 광학 방출 분석, Body Biasing Injection 등. 비침습보다 강력하면서 침습보다 저렴. Skorobogatov(2005)의 정의를 따른다.

**침습(Invasive):** 패시베이션 층까지 제거하고 내부 배선에 직접 접촉하는 공격. 마이크로프로빙, FIB 편집 등. 가장 강력하지만 장비 비용이 높고 칩이 파괴될 수 있음.

### 축 2: 공격 계층

위 침습도 분류는 전통적으로 칩 수준 물리 공격에 적용되는 기준이다. 그러나 현대 하드웨어 보안 위협은 이 범위를 넘어서므로, 다음 계층을 별도로 구분한다:

- **보드/시스템 수준:** 디버그 포트, 버스, DMA, USB, 센서 등 PCB·인터페이스·주변장치 대상 공격.
- **마이크로아키텍처/설계 수준:** 주로 소프트웨어 경로로 CPU·메모리·TEE의 구조적 결함을 악용하는 공격. Spectre, Meltdown, Rowhammer 등. 전통적 침습도 분류(비침습/반침습/침습)와는 다른 축이다. 단, 이 범주의 일부 기법(PUF 물리적 클로닝, FPGA bitstream 물리 캡처 등)은 물리적 접근이 전제될 수 있으므로, "순수 소프트웨어 전용"이라고 단정하지는 않는다.
- **분석 방법론:** DFA, SIFA, SCA+FI 결합 등 결함 주입/관찰 수단과 결합되는 수학적/통계적/체계적 분석 기법. 독립된 공격 수단이 아니라 공격 결과를 해석·증폭하는 계층.

---

## 2. 비침습(Non-Invasive) 물리 공격

### 2.1 사이드채널 공격 (Side-Channel Attacks)

시스템이 의도치 않게 흘리는 물리적 정보(전력, 전자기, 타이밍, 소리 등)를 관찰하여 비밀 데이터를 추출하는 공격 부류.

#### 2.1.1 타이밍 공격 (Timing Attack)

- **원리:** 암호 연산의 실행 시간이 비밀 키 값에 따라 달라지는 것을 통계적으로 분석하여 비밀 키를 복원. 예를 들어 RSA의 모듈러 지수승에서, 키 비트가 1일 때 추가 곱셈이 발생하면 실행 시간이 미세하게 달라진다. 이 차이를 많은 관측에 걸쳐 축적하면 키 비트를 하나씩 결정할 수 있다.
- **대표 사례:** Kocher(1996)의 RSA/DSA 타이밍 공격, Brumley & Boneh(2003)의 OpenSSL RSA 원격 타이밍 공격.
- **대상:** 조건 분기·테이블 조회가 키에 의존하는 모든 암호 구현. 네트워크를 통한 원격 타이밍 공격도 가능.
- **도구:** 통계 분석 스크립트, 고해상도 타이머(rdtsc 등).
- **방어:** 상수 시간(constant-time) 구현이 가장 근본적인 대책. 모든 분기를 키 독립적으로 만들고, 메모리 접근 패턴도 고정. 추가로 RSA 블라인딩(blinding). 랜덤 지연 삽입은 충분한 샘플로 평균화될 수 있어 근본 해결이 아니다.

#### 2.1.2 단순 전력 분석 (SPA, Simple Power Analysis)

- **원리:** 단일 또는 소수의 전력 트레이스에서 암호 연산의 패턴을 육안/단순 분석으로 식별하여 키 비트를 추론. RSA square-and-multiply에서 곱셈(spike)과 제곱(smaller spike)의 패턴이 직접 보이면, 그 순서가 곧 비밀 지수의 비트 시퀀스다.
- **대표 사례:** RSA/ECC 지수 비트 복원, AES 라운드 수 확인.
- **도구:** 오실로스코프(전류 프로브 또는 shunt 저항), ChipWhisperer.
- **방어:** 균일한 연산 흐름. RSA는 Montgomery ladder(항상 곱셈+제곱), ECC는 double-and-add-always. 추가로 셔플링, 마스킹.

#### 2.1.3 차분 전력 분석 (DPA, Differential Power Analysis)

- **원리:** 다수의 전력 트레이스를 수집하고, 키 가설에 따른 전력 소비 모델(Hamming weight 또는 Hamming distance)과 실제 측정값의 상관관계를 통계적으로 분석하여 키를 복원.
- **전력 모델:** (1) Hamming weight 모델: 처리되는 데이터의 1비트 수에 전력이 비례, (2) Hamming distance 모델: 레지스터의 이전 값과 현재 값 사이 비트 변화 수에 비례. 어느 모델이 맞는지는 타깃 아키텍처에 따라 다르다.
- **대표 사례:** Kocher et al.(1999), AES/DES 키 추출.
- **변종:**
  - **CPA (Correlation Power Analysis):** Pearson 상관계수 기반. DPA의 difference-of-means보다 통계 효율이 높아 필요 트레이스 수가 적음. 현재 가장 널리 쓰이는 1차 SCA 기법.
  - **Template Attack:** 프로파일링 단계에서 동일 칩에 대해 다변량 정규 분포 모델을 만들고, 공격 단계에서 최대 우도 매칭. 이론상 최소 트레이스로 키를 복원할 수 있는 가장 강력한 프로파일링 SCA. 단, 동일한 칩/구현에 대한 사전 접근 필요.
  - **MIA (Mutual Information Analysis):** 상호 정보량 기반. 전력 모델이 불확실할 때 유용.
  - **Deep Learning SCA:** CNN, MLP 등 신경망을 이용한 프로파일링 공격. 마스킹·셔플링 대책이 적용된 구현에도 효과적일 수 있어 최근 연구 활발.
- **도구:** ChipWhisperer(오픈소스), Riscure Inspector(상용), LEIA(오픈소스 보드), SCARED(Python).
- **방어:**
  - **부울 마스킹(Boolean Masking):** 중간값에 랜덤 마스크를 XOR하여 전력 소비와 비밀 값의 상관을 끊음. d차 마스킹은 (d+1)차 DPA까지 방어하지만, 차수가 올라갈수록 구현 복잡도와 성능 오버헤드가 급증.
  - **산술 마스킹(Arithmetic Masking):** 모듈러 덧셈으로 마스킹. AES S-box처럼 비선형 연산 전후로 부울↔산술 마스크 변환이 필요.
  - **셔플링(Shuffling):** S-box 연산 순서를 랜덤화하여 타이밍 정렬 방해.
  - **듀얼 레일/상보 로직:** 0→1과 1→0 전이가 항상 동일 전력을 소비하도록 회로 수준 설계. WDDL 등. 면적·전력 오버헤드 2배 이상.
  - **랜덤 지연 삽입:** 가장 저렴하지만 가장 약한 대책.

#### 2.1.4 전자기 분석 (EMA, Electromagnetic Analysis)

- **원리:** 칩이 동작할 때 방출하는 전자기파를 근접 프로브로 측정하여 전력 분석과 동일한 통계 기법을 적용. 전력 분석 대비 장점: (1) 비접촉, (2) 공간 선택성 — 프로브 위치로 특정 회로 블록 겨냥, (3) 전력 필터링 우회.
- **변종:** SEMA, DEMA, CEMA.
- **도구:** EM 프로브(Langer, Riscure), ChipWhisperer + EM 어댑터, 스펙트럼 분석기.
- **Screaming Channels (Camurati et al., USENIX Security 2018):** 혼합 신호(mixed-signal) SoC에서 디지털 회로의 스위칭 노이즈가 RF 송신기의 아날로그 프런트엔드에 커플링되어, 무선 신호 자체에 SCA 정보가 실려 전송되는 현상. 기존 EMA가 수 cm 근접 측정인 반면, Screaming Channels는 수십 m 이상 원거리에서 전력 분석급 정보를 추출할 수 있어 위협 모델이 근본적으로 다르다. BLE SoC(nRF52832)에서 AES 키 추출 시연.
- **방어:** EM 실드/차폐, 스프레드 스펙트럼 클럭(SSCLK), 전류 평탄화, 마스킹.

#### 2.1.5 음향 분석 (Acoustic Side-Channel)

- **원리:** CPU, 커패시터, 전압 레귤레이터 등이 동작 시 발생하는 고주파 소리(코일 울림 등)를 고감도 마이크로 측정하여 연산 패턴 추론. 수십 kHz 대역.
- **대표 사례:** Genkin et al.(2014) 노트북 RSA 키 음향 추출, Genkin et al.(2016) 모바일 ECDSA.
- **방어:** 물리적 방음, noise injection, 상수 시간 구현.

#### 2.1.6 데이터 잔류 공격 (Data Remanence)

- **원리:** SRAM, DRAM, 플래시의 데이터가 전원 차단 후 물리적으로 잔류하는 현상 악용. 냉각 시 잔류 시간 크게 연장.
- **활용:** 콜드부트 공격(§5.5)의 물리적 기반. SRAM PUF는 이 특성을 보안 목적으로 역이용.
- **방어:** 전원 차단 시 즉시 메모리 소거, 메모리 스크램블링, 물리적 접근 제어.

> **참고:** 포톤 방출 분석(Photonic Side-Channel)은 학술적으로 반침습 공격으로 분류하는 것이 표준이다(Skorobogatov 2005). 데캡 또는 후면 연마가 필수적이기 때문이다. §3.2에 배치.

### 2.2 결함 주입 공격 (Fault Injection Attacks)

시스템의 정상 동작 조건을 의도적으로 교란하여 보안 체크 우회, 동작 변조 등을 유도하는 공격 부류. **AUTOGLITCH가 직접 다루는 핵심 영역.**

#### 2.2.1 전압 글리칭 (Voltage Glitching)

- **원리:** VCC 전원 라인에 수십 나노초 동안 급격한 전압 강하(crowbar) 또는 상승을 주입하여 CPU 내부 디지털 로직을 오동작시킴.

- **결함 메커니즘 (상세):** 전압 글리치가 유발하는 결함은 단일 메커니즘이 아니라, 글리치 파라미터(폭·오프셋·진폭·반복)에 따라 여러 경로로 나뉜다. 이것이 AUTOGLITCH의 fault-to-primitive 맵핑과 직결되는 핵심이다:
  - **셋업 타임 위반 → Instruction Skip:** 글리치가 명령어 fetch/decode 시점에 걸리면, 조합 로직의 출력이 다음 클럭 에지 전에 안정화되지 못하고 플립플롭이 이전 값을 래치. 결과적으로 해당 명령이 실행되지 않은 것처럼 보임. Secure boot의 `if(verify_signature())` 분기 체크를 건너뛸 때 주로 이 primitive가 사용됨.
  - **ALU 연산 오류 → Computation Corruption:** 글리치가 ALU 연산 중에 걸리면, 캐리 전파(carry propagation)가 중단되거나 비트 단위 오류 발생. DFA에서 AES 라운드 중간에 이 결함을 주입하면 키 복원에 사용 가능.
  - **메모리 읽기 오류 → Data Corruption:** 플래시/SRAM 읽기 도중 글리치가 걸리면, 읽힌 값의 일부 비트가 오염. 권한 레지스터, RDP 레벨 값 등이 타깃.
  - **플립플롭 메타스테이빌리티 → Stale State:** 글리치가 클럭 에지와 매우 가까운 시점에 걸리면 플립플롭이 메타스테이블 상태에 빠져, 비결정적으로 settle. 통계적으로 특정 방향 편향 가능.
  - **분기 방향 변경 (Branch Direction Change):** 조건 분기의 플래그 평가 또는 분기 판단에 결함이 주입되면 taken/not-taken이 뒤집힘. 이 현상은 두 가지 경로로 발생할 수 있다: (a) **간접적** — 플래그를 설정하는 비교 명령(CMP, TST 등)이 instruction skip되어, 이전 플래그 값으로 분기가 결정됨. 이 경우 근본 원인은 instruction skip이고, 분기 변경은 그 결과다. (b) **직접적** — 분기 명령 자체의 opcode 비트가 오염되어(예: BEQ↔BNE) 분기 조건이 반전됨. 이 경우는 전압 글리칭보다 레이저 FI에서 더 자주 관찰되며, 전압 글리칭에서는 (a)가 지배적이다. AUTOGLITCH의 classifier에서 이 두 경로를 구분하면 결함 모델의 정밀도가 올라간다.

- **글리치 파라미터:**
  - **폭 (Width):** 글리치 펄스의 지속 시간. 너무 짧으면 효과 없고, 너무 길면 칩 리셋/크래시.
  - **오프셋 (Offset):** 트리거 이벤트로부터의 지연 시간. 어떤 명령/연산에 결함이 걸리는지를 결정.
  - **진폭 (Amplitude/Depth):** 전압 강하 깊이.
  - **반복 (Repeat):** 연속 글리치 횟수. ChipWhisperer Husky는 최대 32회 연쇄 글리치 지원.

- **대표 사례:**
  - STM32 RDP Level 2 → Level 0 다운그레이드 (chip.fail) — 옵션 바이트 읽기 시점에 VCC 글리치
  - Trezor One 하드웨어 월렛 SRAM 덤프 — STM32F2의 RDP를 VCC 글리치로 다운그레이드
  - nRF52 시리즈 APPROTECT bypass — 전압 글리치로 디버그 접근 보호 무력화

- **도구:** ChipWhisperer (Lite/Husky/Pro), custom MOSFET 회로, AUTOGLITCH.
- **방어:** 전압 감시기(BOR/BOD) — 글리치가 감지 임계값보다 짧으면 탐지 불가하므로 근본 해결이 아님. 글리치 감지 회로(전용 아날로그 센서). 이중 체크 + 랜덤 지연. 명령 카운터/실행 흐름 검증.

#### 2.2.2 클럭 글리칭 (Clock Glitching)

- **원리:** 타깃 칩에 공급되는 클럭 신호에 짧은 추가 에지를 삽입하거나 클럭 주기를 순간 단축하여 파이프라인 교란.
- **결함 메커니즘:** 핵심은 "조합 로직의 전파 지연보다 짧은 클럭 주기를 강제하는 것". 출력이 아직 새 값으로 전환되지 않아 이전 값이 래치됨(관찰상 instruction skip 효과). 또는 캐리 전파가 절반만 완료된 상태에서 래치되어 부분 오류 발생. 흔히 "NOP화"라고 비유되지만, 실제로 명령이 NOP 바이트로 바뀌는 것은 아니다.
- **장점:** 전압 글리칭보다 파라미터가 적고, 클럭 동기 시스템에서 타이밍 제어가 정밀.
- **제약:** 타깃이 외부 클럭을 사용해야 함. 내부 오실레이터/PLL 사용 시 직접 적용 불가(PLL 입력 클럭 교란으로 간접 효과 가능한 경우 있음).
- **도구:** ChipWhisperer (FPGA 기반 DCM/MMCM 위상 이동), AUTOGLITCH.

#### 2.2.3 리셋 글리칭 (Reset Glitching)

- **원리:** 칩의 RESET 핀에 정밀 타이밍 리셋 펄스를 주입하여 부팅 초기 보안 체크를 교란. 전압 글리칭이 VCC를 타깃으로 하는 반면, 리셋 글리칭은 RESET 라인 자체를 타깃으로 한다.
- **대표 사례:** Xbox 360 Reset Glitch Hack (RGH) — CPU의 RESET 핀에 정밀 타이밍 글리치를 넣어 hypervisor memcmp 체크를 스킵. RGH 2.0, RGH 3.0으로 발전.
- **도구:** 전용 글리치 칩(Coolrunner/Squirt360), FPGA 기반 커스텀 회로.
- **방어:** 리셋 핀 필터링, 내부 POR 회로 강화, 리셋 후 보안 상태 재초기화.

#### 2.2.4 전자기 결함 주입 (EMFI, Electromagnetic Fault Injection)

- **원리:** 칩 표면 위에 고전류 코일 또는 집속 EM 펄스를 가하여, 내부 배선에 유도 전류를 발생시키고 국소적 결함 유발. 급격한 dI/dt 변화가 칩 내부 인덕턴스에 유도 전압을 발생시켜 셋업 타임 위반을 유발.
- **핵심 장점 — 공간 선택성:** 전압 글리칭이 전체 VCC를 교란하는 반면, EMFI는 코일 위치에 따라 칩 내 특정 영역만 교란 가능. 이 공간 선택성이 EMFI의 핵심 차별점이다.

- **공간 맵핑 방법론:** EMFI의 공간 선택성을 체계적으로 활용하려면 XY 래스터 스캔이 필요하다:
  1. **그리드 정의:** 칩 표면을 N×M 격자로 분할. 격자 간격은 EM 코일의 실효 반경에 따라 결정(통상 수백 μm~수 mm).
  2. **래스터 스캔:** XY 스테이지로 코일을 각 격자점에 위치시키고, 동일한 글리치 파라미터(타이밍·전류·펄스 폭)로 반복 시행.
  3. **결과 맵핑:** 각 격자점에서의 결함 유형(정상/리셋/결함 성공/크래시)을 기록하여 2D 열 맵(fault map) 생성.
  4. **관심 영역 정밀 스캔:** 열 맵에서 "결함 성공" 밀집 영역을 찾아 격자 간격을 줄여 재스캔.
  5. **파라미터 최적화:** 관심 영역에서 타이밍·전류를 함께 최적화하여 성공률 극대화.
  - AUTOGLITCH의 EMFI 확장은 이 래스터 스캔 + 자동 분류 + 파라미터 최적화를 하나의 closed-loop 캠페인으로 통합하는 것이 목표다.

- **도구:** ChipSHOUTER (NewAE), PicoEMP (NewAE — 저비용 오픈소스 EMFI), Riscure EM-FI 프로브. XY 스테이지로는 3D 프린터 개조(Aaron Christophel의 Glitch-o-Matic)부터 상용 마이크로매니퓰레이터까지.
- **대표 사례:** 보안 MCU의 secure boot check EMFI 스킵, AES 라운드 오류 유발 후 DFA, PicoEMP + 3D 프린터 자동 XY 스캔.
- **방어:** EM 실드, 센서 메시, 랜덤 지연, 이중 실행, 글리치 감지 센서.

#### 2.2.5 온도/환경 결함

- **원리:** 칩을 극저온 또는 고온에 노출시켜 동작 한계를 넘게 함. 극저온에서 SRAM 데이터 잔류 시간 증가(콜드부트 전제), 고온에서 랜덤 비트 오류 증가.
- **방어:** 온도 센서 + 범위 이탈 시 키 소거/리셋.

---

## 3. 반침습(Semi-Invasive) 공격

데캡하여 다이에 접근하지만, 패시베이션 층은 유지.

### 3.1 광학 결함 주입 (Optical Fault Injection)

#### 3.1.1 레이저 결함 주입 (LFI, Laser Fault Injection)

- **원리:** 집속 레이저 빔(근적외선 1064nm/808nm)을 칩 표면 또는 후면의 특정 트랜지스터에 조사하여, 광전 효과로 PN 접합에 광전류 유도. SRAM 셀 비트 플립이나 조합 로직 일시적 변경 유발.
- **장점:** 공간 정밀도 극히 높음(수 μm, 렌즈에 따라 1μm 이하). DFA에 이상적 — 단일 바이트 정밀 결함 가능. 시간 정밀도도 레이저 펄스 폭으로 제어.
- **도구:** Riscure Laser Station, Alphanov ATLAS, 맞춤형 광학 벤치.
- **방어:** 광 감지 센서, 활성 메시, 후면 코팅, 이중 실행, 에러 감지 코드.

#### 3.1.2 카메라 플래시 / LED 글리칭

- **원리:** 강한 백색광/적외선을 비집속 상태로 칩 표면에 조사. 정밀도 낮지만 장비 저렴.
- **대표 사례:** Skorobogatov & Anderson(2002) 일회용 카메라 플래시 결함 주입.

### 3.2 광학 관찰 (Optical Emission / Probing)

#### 3.2.1 포톤 방출 분석 (Photonic Emission Analysis)

- **원리:** CMOS 트랜지스터 스위칭 시 hot carrier luminescence 현상으로 근적외선 광자가 방출됨. SPAD 또는 InGaAs 카메라로 시간 분해 측정하여 내부 동작 추론.
- **분류:** Skorobogatov(2005) 기준 반침습. 전면은 데캡 필수, 후면은 실리콘 연마 필요.
- **장점:** 비접촉 내부 동작 관찰. DPA와 달리 단일 트레이스에서도 정보 추출 가능할 수 있음.
- **도구:** Hamamatsu PHEMOS, TCSPC 시스템.

#### 3.2.2 열 분석 (Thermal Imaging)

- **원리:** 적외선 열화상 카메라로 칩 표면 온도 분포 관찰. 포톤 방출보다 해상도 낮지만 장비 저렴.

#### 3.2.3 레이저 자극 관찰 (Laser Probing Techniques)

- **EOFM (Electro-Optical Frequency Mapping):** 레이저를 실리콘 후면에 조사하고 반사광의 변조를 측정. 실리콘의 굴절률이 내부 전기장(전압)에 따라 미세하게 변하는 전기광학 효과를 이용. 특정 주파수로 토글하는 내부 신호를 공간적으로 맵핑하여, 클럭 트리·데이터 버스·FSM 상태를 비접촉으로 관찰 가능.
- **TLS (Time-resolved Laser Stimulation) / LVI (Laser Voltage Imaging):** 펄스 레이저를 조사하며 반사광의 위상/진폭 변화를 시간 분해 측정. 내부 신호의 파형을 ps 수준 시간 해상도로 복원. 오실로스코프 프로빙을 광학적으로 수행하는 것과 유사.
- **위협:** EOFM/TLS로 보안 FSM의 상태 전이를 관찰하거나, 암호 엔진의 라운드별 동작을 비접촉으로 분석 가능. 마스킹 대책의 실제 효과를 물리적으로 검증하는 평가 도구로도 사용.
- **도구:** Hamamatsu PHEMOS(통합 플랫폼), Zurich Instruments 등 lock-in 기반 시스템.

### 3.3 후면 분석 (Backside Analysis)

- **원리:** 현대 칩은 전면이 10+층 금속 배선으로 덮여 있어 전면 접근이 사실상 불가. 실리콘 기판 후면을 연마하여 트랜지스터 층에 광학적 접근.
- **활용:** 후면 LFI, 후면 포톤 방출 분석, 후면 EMFI. 현대 나노미터 공정 칩에서는 후면 분석이 표준 접근 경로.
- **방어:** BSI 감지 센서, 후면 실드층/활성 메시, TSV 기반 보호, 후면 코팅.

### 3.4 Body Biasing Injection (BBI)

- **원리:** 칩 후면(실리콘 기판)에 고전압 펄스를 인가하여 기판 전위(body bias)를 변경. 트랜지스터 문턱 전압(Vth)이 변하고, 특정 로직 경로의 전파 지연이 변경되어 셋업 타임 위반 유발. 전압 글리칭이 VCC 전체를 교란하는 것과 달리, BBI는 기판 전위를 직접 조작하므로 전력 공급 필터링을 우회 가능.
- **장점:** 전압 글리칭 대책(전원 필터링, BOR) 우회 가능. 패시베이션 층을 관통하지 않음.
- **분류 논쟁:** 패시베이션을 유지하므로 "반침습"으로 분류하는 것이 일반적이지만, 기판 후면에 직접 전극을 접촉시키기 위해 기판을 가공(연마)해야 하는 경우가 많아, 일부 연구에서는 침습 경계에 걸친다고 본다. 본 문서에서는 "패시베이션 층 유지"를 기준으로 반침습에 배치하되, 이 논쟁이 있음을 명시한다.
- **활용:** 전압 글리칭 대책이 적용된 보안 MCU 평가, secure boot bypass, RDP bypass.
- **도구:** 맞춤형 BBI 프로브 + 고전압 펄서, Riscure 플랫폼.
- **방어:** 기판 전위 모니터링 센서, 활성 후면 실드, dual well 설계.

---

## 4. 침습(Invasive) 공격

패시베이션 층까지 제거, 내부 배선 직접 접촉.

> **현대 공정에서의 침습 공격:** 7nm 이하 공정에서는 금속 배선이 10층 이상이고 최소 피처 크기가 프로빙 바늘보다 작아 전통적 프로빙이 극히 어렵다. 따라서 침습 공격의 실무적 비용이 급격히 증가하고 있으며, FIB+나노프로빙 결합 또는 후면 접근(§3.3)으로의 전환이 일반적이다. 그럼에도 구형 공정(65nm~180nm)의 IoT/자동차/산업용 MCU에서는 여전히 현실적 위협이다.

### 4.1 마이크로프로빙 (Microprobing)

- **원리:** 디캡 + 패시베이션 제거 후, 텅스텐 프로브 바늘을 내부 데이터/주소/제어 버스에 직접 접촉하여 신호 읽기/주입.
- **능력:** 메모리 전체 덤프, 암호 키 직접 읽기, 퓨즈 상태 확인, 신호 주입.
- **한계:** 현대 나노미터 공정에서는 배선 극히 미세하고 10+층 금속이 겹침. FIB로 프로빙 패드를 생성한 뒤 프로빙하는 결합 공격이 대안.
- **도구:** 프로빙 스테이션(FormFactor), SEM 기반 나노프로빙, EBT.
- **방어:** 활성 실드(detection mesh), 버스 암호화, 다층 금속 방호, RO 기반 프로빙 감지 센서.

### 4.2 FIB (Focused Ion Beam) 공격

- **원리:** 집속 이온 빔으로 나노미터 정밀도의 배선 절단(milling), 증착(deposition), 패드 생성.
- **능력:** 활성 실드 우회(reroute attack), 보안 퓨즈 복원, 프로빙 패드 생성, 회로 기능 변경.
- **대표 사례:** Tarnovsky, "Deconstructing a 'Secure' Processor," Black Hat DC, 2010.
- **비용:** 장비 수억 원 이상이지만 시간당 임대 가능.
- **방어:** 랜덤 활성 실드, 다층 방호(iPROBE 프레임워크), FIB 감지 센서(RO 주파수 모니터링), TSV 기반 전후면 보호.

### 4.3 역공학 (Reverse Engineering / Deprocessing)

- **원리:** 층별 식각/연마 + 광학/SEM/TEM 촬영 → 넷리스트 추출.
- **목적:** IP 도용/클론, HW 트로이목마 탐지, 취약점 탐색, 프로빙/FIB 좌표 확보.
- **도구:** SEM, TEM, X-ray tomography, Degate, TechInsights.
- **방어:** 카무플라주 게이트, 로직 락킹, 레이아웃 난독화, split manufacturing.

### 4.4 칩 변조 / 하드웨어 트로이목마

- **유형:** 설계 단계 삽입(RTL/게이트), 제조 단계 삽입(마스크/도핑 변경), FIB 사후 변조.
- **위협:** 백도어, 정보 유출, 서비스 거부, kill switch.
- **탐지:** 골든 모델 비교, 사이드채널 지문, 형식 검증, 런타임 모니터링.

### 4.5 IC 위조 / 재마킹 (Counterfeiting)

- **유형:** 재활용(recycled IC), 등급 재마킹(commercial→military), 오버프로덕션, 역공학 클론.
- **위협:** 신뢰도 저하, 보안 위험(구 버전 알려진 취약점), 공급망 신뢰 훼손. 방산에서 특히 심각.
- **탐지:** 외관 검사, 전기적 테스트, 사이드채널 지문, X-ray, 물리 분석.
- **방어:** 신뢰 공급망(GIDEP, ERAI), PUF 기반 개별 칩 인증, OCM 직구매.

---

## 5. 보드/시스템 수준 공격

### 5.1 디버그 인터페이스 악용

- **대상:** JTAG, SWD, UART, SPI, I2C, cJTAG.
- **원리:** 잠금 미설정/약한 인증의 디버그 포트로 메모리 읽기/쓰기, 코드 실행.
- **대표 사례:** 잠기지 않은 JTAG 펌웨어 덤프, UART root shell, SWD STM32 RDP 미설정, Qualcomm EDL 모드 악용.
- **도구:** OpenOCD, J-Link, ST-Link, Bus Pirate.
- **방어:** 디버그 포트 fuse lock, secure debug authentication, 테스트 핀 제거, 부팅 후 자동 잠금.

### 5.2 Pin2Pwn / 플래시 글리칭

- **원리:** SPI/NAND 플래시 핀을 물리적으로 쇼트 → 부팅 중 펌웨어 로드 방해 → U-Boot 콘솔 폴백. 핵심 취약점은 검증 실패 시 안전한 상태가 아닌 디버그 콘솔로 빠지는 설계 결함.
- **대표 사례:** Brad Dixon, DEF CON 24 (2016). Colin O'Flynn, TP-Link Tapo C200.
- **도구:** 재봉 바늘, SOIC-8 클립, 테이프.
- **방어:** 검증 실패 시 재부팅, 시리얼 콘솔 비활성화, BGA 패키지, secure boot.

### 5.3 버스 스니핑/인젝션

- **대상:** SPI, I2C, CAN, LIN, UART, USB, DDR.
- **기법:** 스니핑(로직 분석기), 인젝션(가짜 데이터), MITM(인터포저).
- **대표 사례:** SPI 플래시 덤프, CAN 인젝션으로 ECU 명령 위조(Miller & Valasek, 2015), eMMC 인터포저.
- **방어:** 버스 암호화, 인증 통신(SecOC for CAN), 내장 메모리, PCB 내부 배선.

### 5.4 DMA 공격 (Direct Memory Access Attack)

- **원리:** PCIe, Thunderbolt, FireWire, USB4 등 DMA 지원 인터페이스를 통해 외부 장치가 CPU/OS를 완전히 우회하고 물리 메모리에 직접 읽기/쓰기.
- **공격 절차:** (1) DMA 지원 포트에 악성 장치 연결, (2) PCIe 열거에서 정상 주변장치 위장, (3) 버스 마스터링 권한 획득, (4) 물리 메모리 직접 접근.
- **대표 사례:**
  - Thunderspy (Ruytenberg, IEEE S&P 2020): Thunderbolt 1/2/3 보안 모델 전체 무력화. 2011~2020년 모든 Thunderbolt 장비 취약.
  - PCILeech (Ulf Frisk): FPGA 기반 오픈소스 DMA 공격 도구. PCIe TLP 수준 직접 메모리 접근.
  - Intel ATR WiGig 원격 DMA: WiGig 독 변조로 무선 DMA 시연.
- **도구:** PCILeech, Screamer PCIe Squirrel, LeetDMA, USB3380-EVB.
- **방어:**
  - **IOMMU:** Intel VT-d, AMD AMD-Vi. DMA 장치의 메모리 접근을 재매핑하여 허용 범위만 접근. 가장 근본적 하드웨어 방어.
  - **Kernel DMA Protection:** Windows 10/11에서 IOMMU로 핫플러그 Thunderbolt 장치 DMA를 로그인 전까지 차단.
  - **포트 비활성화:** BIOS에서 미사용 포트 차단.
  - **IOMMU 방어의 한계와 우회 연구:** IOMMU가 활성화되어 있어도 완전하지 않다. (1) **Pre-boot DMA:** IOMMU는 OS 부팅 후 활성화되므로, UEFI/BIOS 단계에서 DMA가 허용되면 부팅 전 공격이 가능. (2) **ATS(Address Translation Services) 악용:** PCIe ATS를 지원하는 장치가 자체 주소 변환을 수행하면 IOMMU를 우회 가능. (3) **DMA 리매핑 미지원 드라이버:** 레거시 드라이버가 리매핑을 지원하지 않으면 IOMMU 보호가 적용되지 않음. (4) **IOMMU 구현 버그:** 특정 칩셋에서 IOMMU bypass 취약점이 보고된 사례 있음.

### 5.5 콜드부트 공격 (Cold Boot Attack)

- **원리:** DRAM 데이터의 전원 차단 후 잔류 + 냉각으로 잔류 시간 연장 → 커스텀 부트 이미지로 재부팅하여 메모리 덤프.
- **대표 사례:** Halderman et al., "Lest We Remember," USENIX Security, 2009. FDE 키 복원.
- **방어:** 메모리 암호화(AMD SME/SEV, Intel TME/MKTME), 종료 시 키 소거(갑작스러운 전원 차단에는 무력), 물리적 접근 제어.

### 5.6 BadUSB / 악성 주변장치

- **원리:** USB 컨트롤러 펌웨어 변조 또는 전용 공격 장치로 HID/네트워크 어댑터 위장. 자동 키 입력, 네트워크 가로채기 등.
- **대표 사례/도구:** BadUSB (Nohl & Lell, Black Hat 2014), Rubber Ducky (Hak5), O.MG Cable, USB Killer, PoisonTap.
- **방어:** USB 장치 허용목록, 포트 물리적 차단, 장치 열거 제어 정책.

### 5.7 센서 스푸핑 / 아날로그 인젝션

물리적 센서 입력을 위조하거나 아날로그 신호를 주입하여 시스템의 인식·판단을 교란하는 공격. 자동차·드론·로봇·의료기기 등 CPS(Cyber-Physical System)에서 핵심 위협.

#### 5.7.1 GPS Spoofing

- **원리:** 가짜 GPS 위성 신호를 강한 전력으로 송신하여, 수신기가 위조된 위치/시간 정보를 실제로 인식하게 만듦.
- **위협:** 자율주행차·드론 경로 조작, 선박 항로 변경, 타임스탬프 위조(금융·통신 시스템).
- **대표 사례:** 이란의 RQ-170 드론 강제 착륙 주장(2011), 요트/선박 GPS spoofing 시연(Humphreys et al., 2013).
- **도구:** HackRF + GPS-SDR-SIM(연구/CTF 환경), 전용 GPS 시뮬레이터.
- **방어:** 다중 GNSS(GPS+GLONASS+Galileo) 교차 검증, INS(관성 항법) 융합, 신호 인증(Galileo OSNMA), 안테나 방향 검증, 스푸핑 감지 알고리즘(C/N0 급변, 도플러 불일치).

#### 5.7.2 LiDAR / 카메라 스푸핑

- **원리:** 자율주행의 LiDAR 센서에 가짜 반사 레이저 펄스를 주입하여 존재하지 않는 장애물을 만들거나, 실제 장애물을 가림. 카메라에 대해서는 adversarial patch(물리적 스티커)로 인식 교란.
- **대표 사례:** Petit & Shladover(2015) LiDAR relay/spoofing, Cao et al.(2019) LiDAR 포인트 클라우드 주입.
- **방어:** 멀티센서 퓨전(LiDAR+카메라+레이더 교차 검증), 난수 기반 펄스 코딩, 시간 일관성 검증.

#### 5.7.3 초음파 / 음향 센서 인젝션

- **원리:** 초음파를 MEMS 가속도계·자이로스코프에 주입하여 공진(resonance)을 유도, 가짜 가속도/회전 값을 생성. MEMS 마이크에 초음파 명령을 주입하여 음성 비서 제어(DolphinAttack, SurfingAttack).
- **대표 사례:** Son et al.(2015) MEMS 자이로스코프 초음파 교란, Zhang et al.(2017) DolphinAttack — 초음파로 Siri/Alexa/Google Home 제어.
- **방어:** 저역 통과 필터(MEMS 공진 주파수 차단), 소프트웨어 이상치 탐지, 물리적 차폐.

#### 5.7.4 전자기 간섭 (EMI) 기반 아날로그 인젝션

- **원리:** 강한 RF 신호를 센서 케이블이나 ADC 입력에 주입하여 아날로그 신호를 왜곡. 온도 센서, 전류 센서, 의료 장비(심전도, 맥박 산소계) 등에 영향.
- **위협:** 의료 기기의 잘못된 측정값 유도(환자 위험), 산업 제어 시스템의 센서 값 조작.
- **방어:** 입력 필터링, 차폐 케이블, ADC 전 EMI 차단 회로, 다중 센서 교차 검증.

> **네 연구와의 연결:** automotive security(BYD DiLink IVI 등) 연구에서, IVI가 GPS/LiDAR/카메라/CAN 데이터를 소비하는 경로에 센서 스푸핑이 들어가면, IVI 단독 분석만으로는 공격을 탐지하기 어렵다. ECU 수준의 센서 인증(SecOC)과 IVI 수준의 이상 탐지를 함께 볼 필요가 있다.

### 5.8 Evil Maid / 공급망 공격

#### 5.8.1 Evil Maid

- **원리:** 물리 접근 공격자가 장치의 부트로더/펌웨어/하드웨어를 은밀히 변조. 키로거, 부트킷, 백도어 삽입.
- **방어:** TPM measured boot + attestation, secure boot, tamper-evident 봉인.

#### 5.8.2 공급망 공격 (Supply Chain Attack)

- **(1) 파운드리 수준:** 마스크 변경(HW 트로이목마), 도핑 변경, 오버프로덕션.
- **(2) 어셈블리/테스트 수준:** 패키징 중 변조, 테스트 백도어 잔존.
- **(3) 유통 수준:** 재마킹(§4.5), 위조품 혼입.
- **(4) 정비/업데이트 수준:** 현장 정비 중 변조, OTA 경로 가로채기.
- **(5) IP 공급망:** 3rd-party IP core 트로이목마, EDA 도구 변조.
- **(6) 소프트웨어/펌웨어 공급망:** 빌드 환경 감염, 서명 키 탈취, 종속성 주입.
- **방어:** 신뢰된 파운드리(DoD TAS), split manufacturing, PUF 인증, OCM 직구매, secure boot, measured boot + TPM attestation, OTA 서명 검증.

---

## 6. 마이크로아키텍처 / 설계 수준 공격

주로 소프트웨어 경로로 CPU·메모리·TEE의 구조적 특성을 악용하는 공격. 전통적 침습도 분류와는 별개의 축이다. 단, 이 범주의 일부 기법(PUF 물리적 클로닝, FPGA bitstream 물리 캡처 등)은 물리적 접근이 전제될 수 있으므로, "순수 소프트웨어 전용"이라고 일괄 단정하지 않는다.

### 6.1 캐시 사이드채널

- **원리:** 캐시 히트/미스 타이밍 차이로 피해자의 메모리 접근 패턴 추론.
- **주요 기법:** Prime+Probe(공유 메모리 불필요), Flush+Reload(공유 라이브러리, 캐시 라인 해상도), Evict+Reload, Prime+Abort(Intel TSX), Flush+Flush(저잡음).
- **대상:** AES T-table, RSA, KASLR 우회, 키보드 입력 추론 등.
- **방어:** 캐시 파티셔닝(Intel CAT), 상수 시간 메모리 접근(AES-NI), ASLR 강화.

### 6.2 Spectre 계열

- **원리:** 추측 실행 악용. 분기 예측기를 mis-train하여 접근 불가 메모리를 추측적으로 읽고 캐시 흔적을 관찰.
- **변종:** V1(BCB), V2(BTI), V4(SSB), NetSpectre, SpectreRSB, Spectre-BHB(2022), Retbleed(2022 — retpoline 우회).
- **영향:** Intel, AMD, ARM, Apple Silicon, RISC-V 거의 모든 현대 프로세서.
- **방어:** retpoline, IBRS/IBPB, STIBP, 캐시 파티셔닝, speculation barrier(LFENCE).

### 6.3 Meltdown 계열

- **원리:** 추측 실행 중 권한 검사 지연을 악용하여 커널/하이퍼바이저/SGX 메모리를 일시적으로 읽고 캐시에 흔적.
- **변종:** Meltdown(원본), Foreshadow/L1TF, MDS(RIDL, Fallout, ZombieLoad), TAA.
- **방어:** KPTI(커널 페이지 테이블 격리, 성능 오버헤드 5~30% — syscall 빈번한 I/O 워크로드에서 특히 영향), L1D flush, MDS buffer overwrite, TSX 비활성화.

### 6.4 Transient Execution 기타

- **LVI (2020):** Meltdown의 역방향. 버퍼에 값을 주입하여 피해자 추측 실행에 영향.
- **CacheOut / L1DES (2020):** L1 캐시 선택적 축출 + MDS 결합.
- **Downfall / GDS (2023):** Intel AVX2/AVX-512 Gather 명령으로 벡터 레지스터 데이터 유출. Intel 6~11세대.
- **Inception (2023):** AMD Zen 1~4에 phantom speculation 유도.
- **Indirector (2024):** Intel Raptor Lake IBP/BTB 정밀 공격.
- **Hertzbleed (2022):** DVFS에 의한 CPU 주파수 변화를 원격 타이밍으로 관찰. 암호 연산의 데이터 의존적 전력 소비 → DVFS 주파수 변화 → 실행 시간 차이. **주의: transient execution이 아니라 전력 사이드채널의 소프트웨어 관찰 가능한 변종.** Intel, AMD 모두 영향.

### 6.5 DRAM 기반 공격 (Rowhammer)

#### 6.5.1 원리

DRAM 한 행을 반복 activate → 인접 행 커패시터 전하 간섭 → 비트 플립. DRAM 미세화의 근본적 물리 한계.

#### 6.5.2 변종

- Single-sided, Double-sided, TRRespass(2020, TRR 우회), Half-Double(2021, 2행 거리), Blacksmith(2021, 비균일 패턴), RowPress(2023, 오래 열어두기만으로 비트 플립 — activate 카운팅 탐지 우회), ZenHammer(2024, AMD Zen DDR4/DDR5).

#### 6.5.3 원격 변종

- Throwhammer(RDMA), JavaScript Rowhammer(브라우저), Nethammer(네트워크 패킷).

#### 6.5.4 익스플로잇 경로 (비트 플립 → 권한 상승)

- **PTE 비트 플립:** 자기 프로세스의 Page Table Entry에서 물리 주소/권한 비트를 뒤집어 커널 물리 페이지 접근. Google Project Zero(2015) NaCl 탈출.
- **Page Table Spraying:** 물리 메모리의 많은 부분을 PTE로 채워 비트 플립이 PTE에 걸릴 확률 증가.
- **Flip Feng Shui (2016):** 메모리 중복 제거(KSM)를 이용하여 피해자의 민감 페이지와 공격자 페이지를 같은 물리 프레임에 배치 → 비트 플립으로 민감 데이터 변조. **전제 조건:** KSM이 활성화되어 있어야 함. 최신 Linux에서는 KSM이 기본 비활성화되어 있어 이 공격의 실용성이 크게 낮아졌다.
- **Opcode 변조:** 실행 코드의 opcode 비트를 뒤집어 분기 방향 변경/NOP 삽입. 확률적.
- **Drammer (2016):** Android ION 할당자를 이용한 결정적 Rowhammer 익스플로잇.

#### 6.5.5 RAMBleed & ECCploit

- **RAMBleed (2019):** 비트 플립 방향이 인접 데이터에 의존 → 성공/실패 패턴으로 인접 메모리를 한 비트씩 **읽음**. 쓰기가 아닌 읽기 primitive.
- **ECCploit (2019):** ECC 메모리에서 Rowhammer 비트 플립을 악용. ECC가 교정 가능한 오류(1비트)를 교정하는 과정에서 발생하는 타이밍 차이, 또는 ECC가 교정 불가능한 다중 비트 오류를 유도하여, ECC의 보호를 우회. ECC가 있어도 Rowhammer가 완전히 안전하지 않음을 시연.

#### 6.5.6 방어

- ECC(단일 비트 교정, 그러나 ECCploit에 의해 불완전), TRR(TRRespass에 의해 부분 무력화), PARA(확률적), RFM(DDR5 스펙), 리프레시 주기 단축.

### 6.6 소프트웨어 트리거 하드웨어 결함

- **Plundervolt (2019):** Intel SGX enclave 실행 중 소프트웨어 undervolting → AES/RSA 결함 → DFA 키 추출.
- **CLKSCREW (2017):** ARM DVFS로 TrustZone secure world 결함 유발.
- **VoltJockey (2019):** ARM DVFS 유사 공격.
- **V0LTpwn (2020):** AMD SEV undervolting.
- **방어:** 전압/주파수 제어 MSR 잠금(마이크로코드 업데이트로 undervolting 비활성화), SGX/TZ 전환 시 전압 안정화 대기, DVFS 범위 제한.

### 6.7 TrustZone / SGX / TEE 공격

- **공격 벡터:**
  - Foreshadow/L1TF(§6.3): SGX enclave 유출.
  - SGAxe(2020): CacheOut으로 quoting enclave 공격 → attestation 키 추출.
  - Plundervolt/CLKSCREW(§6.6): 소프트웨어 결함 주입.
  - TrustZone 물리적 글리칭: 전압/EMFI로 secure→non-secure 전환 교란.
  - SEVered(2018): AMD SEV 게스트 메모리 매핑 조작.
  - **Controlled-channel attack:** 하이퍼바이저/OS가 enclave의 페이지 테이블을 조작하여 페이지 폴트를 유도, enclave의 메모리 접근 패턴을 페이지 수준에서 추적. SGX의 신뢰 모델(OS를 신뢰하지 않음)에서 OS가 공격자인 시나리오에서 특히 위협적. Xu et al.(2015) "Controlled-Channel Attacks: Deterministic Side Channels for Untrusted Operating Systems."
- **방어:** 마이크로코드 업데이트, 메모리 암호화+무결성(SEV-SNP RMP), 결함 감지, attestation 강화, ORAM(Oblivious RAM — controlled-channel 대책).

### 6.8 FPGA / Bitstream 공격

- **공격 벡터:** Bitstream 역공학, Bitstream 변조, Starbleed(2020, Xilinx 7 시리즈 bitstream 암호화 우회), EMFI on FPGA, JackHammer, RO 기반 전력 SCA(클라우드 FPGA 멀티테넌트).
- **방어:** Bitstream 암호화+인증(AES-GCM), secure boot for FPGA, eFuse key storage, 테넌트 격리.

### 6.9 PUF 공격

- **공격 벡터:**
  - **ML 모델링 공격:** CRP를 수집 → ML 모델로 response 예측. Arbiter PUF, XOR Arbiter PUF 등 취약(Rührmair et al., 2010, 2013).
  - **SCA 기반 CRP 유출:** 전력/EM으로 PUF 내부 지연/상태 관찰.
  - **물리적 클로닝:** 역공학으로 PUF 구조 관찰/복제(Helfmeier et al., 2013).
  - **환경 조작:** 온도/전압 변화로 response 패턴 분석.
- **방어:** Controlled PUF(CRP 접근 제한), ML 저항성 설계(interpose PUF), lockdown 프로토콜, fuzzy extractor.

### 6.10 Covert Channel (은닉 채널)

- **원리:** 사이드채널이 "비의도적 유출"이면, covert channel은 "의도적 은닉 통신". 협력하는 프로세스/VM이 하드웨어 자원 공유 상태로 데이터 교환.
- **유형:** 캐시 기반(LLC, 수백 Kbps~Mbps), 메모리 버스 경합, 전력/온도 기반, DRAM 기반.
- **위협:** 클라우드 테넌트 격리 우회, 에어갭 시스템 데이터 유출.
- **방어:** 하드웨어 자원 파티셔닝, 시간 파티셔닝, noise injection.

---

## 7. 분석 방법론

결함 주입/관찰 수단과 결합되어 비밀 키를 복원하거나 공격 효과를 체계적으로 증폭하는 분석 기법. **독립된 공격 수단이 아니라, 공격 결과를 해석·증폭하는 계층이다.**

### 7.1 차분 결함 분석 (DFA, Differential Fault Analysis)

- **원리:** 암호 연산 중 결함을 주입하여 결함 암호문을 얻고, 정상 암호문과의 차이를 수학적으로 분석해 비밀 키 복원.

- **AES DFA 수학적 뼈대 (Piret-Quisquater):**
  1. AES-128의 9번째 라운드(0-indexed 라운드 8, 마지막에서 2번째) MixColumns 입력에 단일 바이트 결함 주입.
  2. MixColumns의 확산 특성에 의해, 결함이 1바이트 → 4바이트로 확산되어 9라운드 상태에 영향.
  3. 9라운드의 ShiftRows + SubBytes를 거쳐 10라운드(마지막) 입력에서 4바이트가 오염됨.
  4. 정상 암호문 C와 결함 암호문 C\*의 차이를 계산: ΔC = C ⊕ C\*
  5. 마지막 라운드 키 K₁₀의 4바이트에 대해 후보 값을 설정하고, AddRoundKey를 역연산한 뒤 SubBytes를 역적용하여 9라운드 상태 차이를 계산.
  6. 이 차이가 MixColumns의 역연산과 일관성이 있는지 검증. 일관성 있는 키 후보만 남김.
  7. 1개의 결함 암호문으로 키 후보가 약 2³² → 2⁸ 수준으로 축소. 2개의 결함 암호문이면 유일한 키 결정.
  8. K₁₀에서 AES 키 스케줄을 역으로 돌려 원래 키 K₀ 복원.

- **RSA-CRT DFA (Bellcore, Boneh et al. 1997):** RSA-CRT 서명에서 하나의 CRT 분기(mod p 또는 mod q)에만 결함이 주입되면, 정상 서명 S와 결함 서명 S\*로부터 gcd(S - S\*, N)으로 소인수 p 또는 q를 직접 추출. 단 한 번의 결함으로 RSA 키 완전 파괴.

- **결함 주입 수단:** 전압 글리칭, 클럭 글리칭, 레이저 FI, EMFI 등 어느 것이든 결합 가능. 레이저 FI가 단일 바이트 정밀 결함에 최적이나, 전압/EMFI로도 충분한 시도를 통해 유용한 결함 획득 가능.
- **AUTOGLITCH 연결:** mapper에서 "AES round fault" primitive가 식별되면, DFA solver(예: phoenixAES)와 파이프라인으로 연결하여 키 추출 자동화 가능.

### 7.2 SIFA / FTA / 기타 결함 분석

- **SIFA (Statistical Ineffective Fault Attacks, TCHES 2018):** 결함이 "효과가 없었던" 경우(출력이 변하지 않은 경우)만 모아 통계 분석. 대부분의 DFA 대책(감염 대책, 출력 비교)을 우회. 매우 위협적.
- **FTA (Fault Template Attacks):** 결함의 물리적 특성(어느 비트가 뒤집히는지)을 템플릿으로 모델링.
- **Safe-Error Attack:** 결함이 실제 계산에 영향을 미쳤는지 여부 자체가 비밀 키 비트 정보를 누출. RSA Montgomery ladder에 대한 강력한 공격.

### 7.3 SCA + FI 결합 공격

실전에서는 사이드채널 분석(SCA)과 결함 주입(FI)을 독립적으로 사용하는 것보다, 둘을 결합하여 공격 효과를 증폭하는 경우가 점점 많아지고 있다. 이 결합이 바로 AUTOGLITCH의 observer/classifier 아키텍처가 자동화하려는 핵심이다.

#### 7.3.1 SCA → FI (관찰이 결함 주입을 안내)

- **트리거 최적화:** 전력/EM 트레이스에서 타깃 연산(예: AES SubBytes, secure boot 서명 검증)의 정확한 시간 위치를 SCA로 먼저 파악한 뒤, 그 시점에 맞춰 글리치를 주입. "언제 글리치를 넣어야 하는지"를 SCA가 알려줌.
- **공간 타깃팅 (EMFI):** EM 프로브로 칩 표면을 스캔하여, 타깃 로직 블록이 가장 강한 EM 방출을 보이는 위치를 파악 → 그 위치에 EMFI 코일을 배치. "어디에 글리치를 넣어야 하는지"를 SCA가 알려줌.
- **AUTOGLITCH 연결:** AUTOGLITCH의 observer가 하는 일이 바로 이것이다 — 글리치 실행 후 타깃의 반응(전력/EM/UART 출력 등)을 관찰하고, 결과를 classifier로 분류하여 다음 글리치 파라미터를 optimizer에게 피드백. SCA가 closed-loop의 "눈" 역할을 한다.

#### 7.3.2 FI → SCA (결함이 분석을 가능하게 함)

- **DFA (§7.1):** 결함 주입 + 암호문 비교 → 키 복원. 가장 고전적인 FI→SCA(정확히는 FI→수학적 분석) 결합.
- **결함으로 마스킹 우회:** 마스킹된 암호 구현에 결함을 주입하여 마스크를 오염시키면, SCA 대책이 무력화되어 1차 DPA로도 키를 추출할 수 있음. 결함이 "방어를 먼저 깨고", SCA가 "깨진 방어 뒤의 비밀을 읽는" 구조.
- **SIFA (§7.2):** 결함의 효과/비효과 패턴을 통계적으로 분석. FI 결과를 통계적 SCA처럼 처리.

#### 7.3.3 동시 결합 (Concurrent SCA+FI)

- **Combined attack (Roche et al., 2011):** 결함을 주입하면서 동시에 전력 트레이스를 수집. 결함에 의해 마스킹의 통계적 독립성이 깨지면, 결함 주입 시점의 전력 트레이스에서 키 종속 정보가 유출됨. 이론적으로 어떤 차수의 마스킹이든 1차 결함으로 무력화 가능.

### 7.4 HW Fault Injection → SW 보안 분석 연결

결함 주입에서 식별된 fault primitive가 실제 소프트웨어의 어떤 보안 판단을 깨뜨릴 수 있는지를 체계적으로 분석하는 방법론. AUTOGLITCH의 fault-to-primitive 맵핑이 "하드웨어 결함 유형"을 분류하는 것이라면, 이 단계는 "그 결함이 소프트웨어에서 무엇을 의미하는가"로 번역하는 과정이다.

#### 7.4.1 Fault Model → Code-Level Impact Mapping

소프트웨어 바이너리를 분석하여 "글리칭으로 스킵 가능한 보안 체크 포인트"를 사전에 식별하는 프레임워크:

1. **보안 결정 지점 식별:** 바이너리/소스에서 보안 판단을 내리는 코드 패턴을 추출.
   - 서명/해시 검증: `if(verify_signature(...))`, `if(memcmp(hash, expected, 32) == 0)`
   - 접근 제어: `if(is_authenticated)`, `if(privilege_level >= REQUIRED)`
   - 설정 읽기: `rdp_level = READ_OPTION_BYTE(OB_RDP)`, `approtect = NRF_UICR->APPROTECT`
   - 루프 조건: `for(i=0; i<NUM_ROUNDS; i++)` (AES 라운드 수 단축 가능)

2. **Fault Primitive 매핑:** 각 결정 지점에 대해, 어떤 fault primitive가 적용 가능한지 평가.
   - `if(verify())` → Instruction Skip(CMP 또는 BNE 스킵)으로 검증 우회
   - `memcmp` 루프 → Instruction Skip(비교 루프 조기 종료)
   - 옵션 바이트 읽기 → Data Corruption(읽힌 RDP 값 오염)
   - AES 라운드 → ALU Corruption(DFA용 결함)

3. **글리치 윈도우 추정:** 각 결정 지점이 실행되는 시간(트리거 이벤트 대비 오프셋)을 정적 분석(명령어 수 × 클럭 사이클) 또는 동적 분석(SCA 트리거 — §7.3.1)으로 추정.

4. **공격 가능성 판단:**
   - 단일 instruction skip으로 깨지는가? → 고위험 (글리칭 난이도 낮음)
   - 이중 체크가 있는가? → 두 번 모두 스킵해야 하므로 난이도 급증
   - 검증 후 추가 무결성 체크가 있는가? → 검증 스킵 후에도 다음 단계에서 탐지될 수 있음
   - 결함 시 fail-safe(재부팅/잠금)인가, fail-open(콘솔/기본 허용)인가?

5. **AUTOGLITCH 연결:** AUTOGLITCH의 fault-to-primitive mapper가 "instruction skip at offset X"를 보고하면, 이 방법론으로 "offset X에서 어떤 보안 판단이 실행되는가"를 역추적하여, 글리치의 보안 영향(security impact)을 자동으로 평가할 수 있다. 이것이 "fault primitive"에서 "exploit primitive"로의 승격이다.

> **컴파일러 최적화 주의:** 위 분석에서 "소스 코드의 보안 체크 포인트"와 "실제 바이너리의 명령어 배치"는 컴파일러 최적화(`-O2` 이상)에 의해 크게 달라질 수 있다. `if(verify())` 체크가 인라인되거나, 분기가 제거(dead code elimination)되거나, 루프가 언롤링되면, 소스 기반 fault model이 바이너리에서 유효하지 않을 수 있다. 따라서 fault model은 **반드시 최종 바이너리(컴파일된 어셈블리)** 기준으로 구축해야 하며, 소스 분석은 후보 지점 선별의 보조 수단으로만 사용해야 한다.

#### 7.4.2 관련 도구/연구

- **FiSim / ARCHIE:** 결함 주입을 시뮬레이션하여 바이너리의 어떤 명령어에 결함이 걸리면 어떤 결과가 나오는지 사전 평가. AUTOGLITCH의 "오프라인 분석" 보조 도구로 활용 가능.
- **Timmers & Spruyt (Black Hat Europe 2016):** Secure boot bypass를 위한 글리치 윈도우 식별 방법론을 실전에서 시연.
- **fault-injection-library (Riscure):** 결함 모델별 소프트웨어 영향을 체계적으로 분류하는 상용 프레임워크.

---

## 8. 기법 간 관계도 및 AUTOGLITCH 연결점

### 공격 기법의 계층적 관계

```
하드웨어 공격
│
├─ 칩 수준 물리 공격 (침습도 기준)
│  ├─ 비침습
│  │  ├─ 사이드채널: SPA, DPA, CPA, EMA, 타이밍, 음향
│  │  └─ 결함 주입: 전압 글리칭, 클럭 글리칭, 리셋 글리칭, EMFI
│  ├─ 반침습 (데캡, 패시베이션 유지)
│  │  ├─ 레이저 FI, 광학 FI
│  │  ├─ 포톤 방출 분석
│  │  └─ BBI (Body Biasing Injection)
│  └─ 침습 (패시베이션 제거, 직접 접촉)
│     ├─ 마이크로프로빙, FIB
│     ├─ 역공학 / Deprocessing
│     └─ HW 트로이목마, IC 위조
│
├─ 보드/시스템 수준 공격
│  ├─ 디버그 인터페이스: JTAG, SWD, UART
│  ├─ Pin2Pwn / 플래시 글리칭
│  ├─ 버스: SPI 스니핑, CAN 인젝션, eMMC MITM
│  ├─ DMA: Thunderspy, PCILeech
│  ├─ 콜드부트
│  ├─ BadUSB / 악성 주변장치
│  ├─ 센서 스푸핑: GPS, LiDAR, 초음파/MEMS, EMI
│  └─ Evil Maid / 공급망
│
├─ 마이크로아키텍처/설계 수준
│  ├─ 캐시 SCA: Prime+Probe, Flush+Reload ...
│  ├─ Spectre: V1, V2, V4, BHB, Retbleed ...
│  ├─ Meltdown: L1TF, MDS, ZombieLoad ...
│  ├─ Transient: LVI, Downfall, Inception, Hertzbleed ...
│  ├─ DRAM: Rowhammer, RowPress, ZenHammer, RAMBleed, ECCploit
│  ├─ SW 트리거 HW 결함: Plundervolt, CLKSCREW
│  ├─ TEE: SGX/TZ/SEV, Controlled-Channel
│  ├─ FPGA: Starbleed, RO SCA, JackHammer
│  ├─ PUF: ML 모델링, 물리적 클로닝
│  └─ Covert Channel
│
└─ 분석 방법론 (공격 수단과 결합)
   ├─ DFA (Piret-Quisquater, Bellcore)
   ├─ SIFA / FTA / Safe-Error
   ├─ SCA+FI 결합 (트리거 최적화, 마스킹 우회, Combined Attack)
   └─ HW FI → SW 보안 분석 (fault primitive → exploit primitive)
```

### AUTOGLITCH 포지셔닝

AUTOGLITCH는 위 분류에서 **칩 수준 비침습 결함 주입**을 핵심 범위로 하되, 분석 방법론 계층까지 아우르는 연구 프레임워크다:

1. **현재 핵심:** 전압/클럭 글리치의 closed-loop 자동 탐색 + fault-to-primitive 맵핑
2. **ChipWhisperer 백엔드 통합:** 하드웨어 글리치 생성 + Bayesian/RL 최적화 + observer/classifier/mapper
3. **EMFI 확장:** ChipSHOUTER/PicoEMP + XY 스테이지 → 공간 스캔 자동화 (§2.2.4 공간 맵핑)
4. **SCA+FI 결합 (§7.3):** observer가 전력/EM 트레이스로 글리치 효과를 분류 → closed-loop의 "눈"
5. **DFA 파이프라인 (§7.1):** mapper에서 "AES round fault" → DFA solver → 키 추출 자동화
6. **SW 보안 분석 연결 (§7.4):** fault primitive → code-level impact → exploit primitive 승격
7. **BBI 확장:** BBI 백엔드 추가 시 전압 글리칭 대책이 적용된 칩까지 커버
8. **Anti-tamper 평가:** secure boot bypass, debug lock bypass, tamper detector 내성 평가 자동화

### 연구 확장 방향

| 확장 방향 | 필요 추가 요소 | 기대 결과 |
|----------|-------------|----------|
| EMFI 공간 스캔 | EMFI 프로브 + XY 스테이지 | fault map 자동 생성, 관심 영역 정밀 탐색 |
| DFA 파이프라인 | 결함 암호문 수집기 + DFA solver | AES/RSA 키 추출 자동화 |
| SCA+FI observer 강화 | 전력/EM 캡처 통합 | 글리치 타이밍 자동 최적화 |
| SW 분석 연결 | 바이너리 분석기 + fault model | 보안 결정 지점 자동 식별 |
| BBI 연동 | BBI 프로브 + 고전압 펄서 | VCC 필터링 우회 평가 |
| 센서 스푸핑 연계 | GPS/LiDAR/CAN 모듈 | automotive anti-tamper 평가 |
| 방산/고신뢰 평가 | 안전 정책 + FIPS/CC 보고서 템플릿 | anti-tamper assurance 프레임워크 |

---

## 9. 참고문헌 및 추천 자료

### 핵심 서베이 / 교과서

- Mangard, S., Oswald, E., Popp, T., *Power Analysis Attacks: Revealing the Secrets of Smart Cards*, Springer, 2007.
- Skorobogatov, S., "Semi-invasive attacks — A new approach to hardware security analysis," University of Cambridge, UCAM-CL-TR-630, 2005.
- Mishra, J., Sahay, S. K., "Modern Hardware Security: A Review of Attacks and Countermeasures," arXiv:2501.04394, 2025.
- "A Comprehensive Survey on Hardware-Software Co-Protection," IACR ePrint 2024/1892, 2024.

### 사이드채널 분석

- Kocher, P., "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems," CRYPTO, 1996.
- Kocher, P., Jaffe, J., Jun, B., "Differential Power Analysis," CRYPTO, 1999.
- Camurati, G., Poeplau, S., Muench, M., Hayes, T., Francillon, A., "Screaming Channels: When Electromagnetic Side Channels Meet Radio Transceivers," USENIX Security, 2018.
- Genkin, D., Shamir, A., Tromer, E., "RSA Key Extraction via Low-Bandwidth Acoustic Cryptanalysis," CRYPTO, 2014.

### 결함 주입 / 글리칭 / DFA

- Bar-El, H., Choukri, H., Naccache, D., Tunstall, M., Whelan, C., "The Sorcerer's Apprentice Guide to Fault Attacks," *Proceedings of the IEEE*, 94(2), 2006.
- Piret, G., Quisquater, J.-J., "A Differential Fault Attack Technique against SPN Structures, with Application to the AES and Khazad," CHES 2003.
- Boneh, D., DeMillo, R. A., Lipton, R. J., "On the Importance of Checking Cryptographic Protocols for Faults," Eurocrypt 1997.
- Dobraunig, C., Eichlseder, M., Korak, T., Mangard, S., Mendel, F., Primas, R., "SIFA: Exploiting Ineffective Fault Inductions on Symmetric Cryptography," TCHES 2018(3).
- O'Flynn, C., Chen, Z., "ChipWhisperer: An Open-Source Platform for Hardware Embedded Security Research," COSADE 2014.
- Timmers, N., Spruyt, A., "Bypassing Secure Boot using Fault Injection," Black Hat Europe, 2016.
- Roche, T., Lomné, V., Khalfallah, K., "Combined Fault and Side-Channel Attack on Protected Implementations of AES," CARDIS 2011.
- chip.fail, "Voltage Fault Injection on STM32," https://chip.fail/

### 마이크로아키텍처 / DRAM

- Kocher, P. et al., "Spectre Attacks: Exploiting Speculative Execution," IEEE S&P, 2019.
- Lipp, M. et al., "Meltdown: Reading Kernel Memory from User Space," USENIX Security, 2018.
- Kim, Y. et al., "Flipping Bits in Memory Without Accessing Them: An Experimental Study of DRAM Disturbance Errors," ISCA, 2014.
- Moghimi, D. et al., "Downfall: Exploiting Speculative Data Gathering," USENIX Security, 2023.
- Jattke, P. et al., "Blacksmith: Scalable Rowhammering in the Frequency Domain," IEEE S&P, 2022.
- Luo, H. et al., "RowPress: Amplifying Read Disturbance in Modern DRAM Chips," ISCA, 2023.
- De Clercq, R. et al., "ZenHammer: Rowhammer Attacks on AMD Zen-Based Platforms," USENIX Security, 2024.
- Xu, Y., Cui, W., Peinado, M., "Controlled-Channel Attacks: Deterministic Side Channels for Untrusted Operating Systems," IEEE S&P, 2015.
- Cojocar, L. et al., "Exploiting Correcting Codes: On the Effectiveness of ECC Memory Against Rowhammer Attacks (ECCploit)," IEEE S&P, 2019.

### 침습 / DMA / 공급망

- Tarnovsky, C., "Deconstructing a 'Secure' Processor," Black Hat DC, 2010.
- Helfmeier, C. et al., "Cloning Physically Unclonable Functions," IEEE HOST, 2013.
- Rührmair, U. et al., "PUF Modeling Attacks on Simulated and Silicon Data," *TIFS*, 2013.
- Ruytenberg, B., "Thunderspy: When Lightning Strikes Thrice," IEEE S&P, 2020.
- Frisk, U., "PCILeech," https://github.com/ufrisk/pcileech
- Halderman, J. A. et al., "Lest We Remember: Cold Boot Attacks on Encryption Keys," USENIX Security, 2009.

### 센서 스푸핑

- Humphreys, T. E. et al., "Assessing the Spoofing Threat: Development of a Portable GPS Civilian Spoofer," ION GNSS, 2008.
- Cao, Y. et al., "Adversarial Sensor Attack on LiDAR-based Perception in Autonomous Driving," ACM CCS, 2019.
- Son, Y. et al., "Rocking Drones with Intentional Sound Noise on Gyroscopic Sensors," USENIX Security, 2015.
- Zhang, G. et al., "DolphinAttack: Inaudible Voice Commands," ACM CCS, 2017.

### 도구

- **ChipWhisperer:** https://chipwhisperer.readthedocs.io/ (SCA + FI 오픈소스)
- **AUTOGLITCH:** https://github.com/R00T-Kim/autoglitch (closed-loop FI 자동화)
- **PicoEMP:** https://github.com/newaetech/PicoEMP (저비용 EMFI 오픈소스)
- **ChipSHOUTER:** NewAE Technology (고전압 EMFI)
- **PCILeech:** https://github.com/ufrisk/pcileech (DMA 공격)
- **Riscure Inspector:** 상용 SCA/FI 분석
- **SCARED:** https://gitlab.com/eshard/scared (Python SCA 라이브러리)
- **phoenixAES:** https://github.com/SideChannelMarvels/JeanGrey (AES DFA solver)
- **OpenOCD:** 오픈소스 JTAG/SWD 디버거
- **GPS-SDR-SIM:** https://github.com/osqzss/gps-sdr-sim (GPS spoofing 연구용)

---

> **면책:** 이 문서는 교육 및 연구 목적으로 작성되었으며, 모든 기법은 합법적 범위 내(자체 소유 장비, CTF, 허가된 보안 평가)에서만 사용해야 한다. 실제 시스템에 대한 비인가 공격은 법적 처벌 대상이다.
