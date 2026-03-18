# Module 06: PE204 (Ingenic T31L) 공략 가이드

> 예상 소요: 3-4주

이 모듈은 개별 실습의 모음이 아니라, 6개 Phase로 구성된 **연속 공격 프로젝트**다. 각 Phase는 이전 Phase의 결과물 위에 구축된다.

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

1. PE204 PCB에서 T31L SoC의 VCC, GND, UART 테스트 포인트를 찾고 계측 장비를 연결할 수 있다.
2. T31L U-Boot 부트 시퀀스에서 인증 체크(checksum verification, autoboot) 시점을 식별할 수 있다.
3. 글리치 타이밍 윈도우를 부트 로그 타임스탬프 기반으로 계산할 수 있다.
4. AUTOGLITCH로 PE204에 대한 자동화된 fault injection 캠페인을 실행할 수 있다.
5. 재현 가능한 fault primitive를 달성하고 증거 패키지를 구성할 수 있다.

---

## 2. 핵심 개념 테이블

| 개념 | 설명 | PE204 공략 관련성 |
|------|------|-------------------|
| **Target reconnaissance** | 공격 대상 PCB의 물리적 분석. SoC, flash, PMIC, DDR 등 주요 IC를 식별하고, VCC 레일 경로를 추적하고, 디커플링 커패시터 위치를 기록한다. 데이터시트와 멀티미터 도통 측정을 병행한다. | PE204는 Ingenic T31L SoC(MIPS XBurst, 1008MHz), XM25QH64C 8MB SPI flash, 64MB DDR을 탑재한 IP 카메라 보드다. T31L core VCC 핀을 데이터시트에서 확인하고, PCB 트레이스를 따라가서 크라우바 연결 지점을 결정해야 한다. 디커플링 캡의 위치가 글리치 효과에 직접적으로 영향을 미친다. |
| **Boot sequence analysis** | 임베디드 시스템의 부트 과정을 UART 로그로 분석하여 보안 검증 시점을 파악한다. SPL -> U-Boot -> Kernel 전환점, checksum verification, autoboot countdown 등이 핵심 이벤트다. 각 이벤트 간 시간 간격(ms 단위)을 정밀 측정한다. | T31L은 U-Boot 2013.07을 사용하며, UART ttyS1 115200 baud로 부트 로그를 출력한다. "Hit any key to stop autoboot: 0"과 "Verifying Checksum ... OK" 시점이 글리치 타깃 후보다. 이 두 시점 사이, 또는 각 시점에서의 인증 로직 실행 구간이 글리치 타이밍 윈도우가 된다. |
| **Glitch timing window** | 보안 검증 코드가 실행되는 시간 구간. 이 윈도우 내에 글리치를 주입해야 인증 우회 가능성이 있다. 윈도우가 좁을수록(us 단위) 정밀한 타이밍이 요구된다. offset 파라미터가 부트 시작(또는 trigger) 이후 글리치 주입까지의 지연 시간을 제어한다. | T31L의 U-Boot checksum verification은 수 ms 내에 완료될 수 있다. AUTOGLITCH의 offset 파라미터(기본 범위 0-50us, 확장 가능)와 ext_offset(최대 1,000,000us = 1초)을 조합하여 부트 시작 후 수백 ms ~ 수초 시점의 인증 체크를 공략한다. `rpi_glitch_bridge`의 max_offset_us는 5,000,000(5초)까지 허용한다. |
| **Fault classification** | AUTOGLITCH가 글리치 후 타깃 응답을 자동으로 분류한다. `normal`(정상 동작), `reset`(타깃 리셋), `crash`(비정상 중단), `instruction_skip`(명령 건너뜀), `data_corruption`(데이터 손상), `auth_bypass`(인증 우회), `unknown`(미분류). classifier 설정은 `configs/default.yaml`의 `classifier.fault_classes` 참조. | PE204 공략에서 `normal`과 `reset`은 실패이며, `instruction_skip` 또는 `auth_bypass`가 목표 fault class다. 1000+ trial 캠페인에서 non-NORMAL, non-RESET 결과가 1건이라도 나오면 해당 파라미터 조합을 중심으로 밀도 높은 탐색을 수행한다. |
| **Campaign automation** | AUTOGLITCH closed-loop pipeline: Optimizer.suggest() -> Hardware.execute() -> Observer.collect() -> Classifier.classify() -> Mapper.map() -> Optimizer.observe(). Bayesian optimization(BO)이 초기 random 탐색 후 promising 영역을 자동으로 집중 탐색한다. 기본 n_initial=50 random trials 후 BO acquisition(EI) 전환. | PE204 캠페인은 offset 범위를 Phase B에서 식별한 인증 윈도우로 제한하고, width를 1-50us 범위로 설정한다. Random exploration 후 BO가 fault를 유발한 파라미터 근처를 자동으로 집중 탐색한다. RL(PPO) 백엔드로 전환하여 장기 학습도 가능하다. |

---

## 3. 필수 자료

### 저장소 내부 문서

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] `docs/hardware_setup_diagram.svg` | 회로도 | PSU -> IRLZ44N -> VCC_T31 -> PE204 전원 경로, IRLML6344 크라우바 경로, RPi GPIO 핀(BCM 18/23/24), 오실로스코프 CH1-CH3 프로브 위치. PE204 타깃 박스에 VCC/GND/UART 연결점이 표기되어 있다. |
| [무료] `docs/HARDWARE_BOM.md` | 부품 목록 | 연구실용 BOM B: Rigol DS1054Z(4ch DSO), KORAD KA3005D(벤치 PSU), RPi 5, 로직 애널라이저, ESD 장비. PE204 공략 시 BOM B 수준의 관측 장비가 권장된다. |
| [무료] `docs/SAFETY.md` | 안전 정책 | SafetyController 제한값, RecoveryExecutor circuit breaker(failure_threshold: 5, recovery_timeout_s: 10). PE204 실험 시 연속 실패 5회 도달 시 자동 차단. |
| [무료] `docs/REAL_HARDWARE_CHECKLIST.md` | 운영 체크리스트 | 실패 시 중단 기준 9개 항목. 배선 불안정, timeout/reset rate 초과, binding lock 미해제 시 즉시 중단. |
| [무료] `docs/RUNBOOK.md` | 운영 가이드 | detect -> setup -> doctor -> preflight -> run 전체 CLI 시퀀스. soak(장시간), queue(연속), benchmark 실행 방법. |
| [무료] `src/tools/rpi_glitch_bridge.py` | Python 소스 | GPIO 핀 매핑(glitch=18, reset=23, trigger_out=24), `autoglitch.v1` JSONL 프로토콜, execute 명령의 파라미터 처리(width/offset/voltage/repeat/ext_offset), 파라미터 검증 로직(max_width_us=5000, max_repeat=128). |
| [무료] `configs/default.yaml` | YAML 설정 | safety 제한값(width_max: 50, offset_max: 50, voltage_abs_max: 1.0), optimizer 설정(BO n_initial: 50, acquisition: EI), preflight 기준(max_timeout_rate: 0.05, max_reset_rate: 0.10), recovery 정책(max_attempts: 3, circuit_breaker failure_threshold: 5). |

### 외부 자료

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] OpenIPC 프로젝트 (openipc.org) | 웹/GitHub | Ingenic T31 대안 펌웨어 프로젝트. T31L 관련 하드웨어 정보, 부트 절차, 메모리 맵 참고. U-Boot 환경변수 구조를 이해하는 데 유용하다. |
| [무료] George Hilliard Ingenic 블로그 시리즈 (george-hilliard.com) | 블로그 | Ingenic SoC 리버스 엔지니어링 기록. T31 계열의 부트 과정, clkgr 레지스터, MIPS XBurst 특이사항 등 실전 정보. |
| [무료] MIPS32 Architecture for Programmers Vol. I-III (MIPS Technologies) | PDF 사양서 | MIPS XBurst의 기반 아키텍처. 명령어 파이프라인 구조를 이해하면 instruction_skip fault가 어떤 명령을 건너뛰는지 추론할 수 있다. Vol. I "Introduction", Vol. II "Instruction Set" 참조. |
| [무료] SEC Consult "SECGlitcher" 블로그 시리즈 | 블로그 | 실전 전압 글리칭 사례. 파라미터 스윕 전략, fault classification 방법론, 재현성 확보 절차 참고. |
| [유료] The Hardware Hacking Handbook, Ch 7 "Voltage Fault Injection" + Ch 8 "Exploiting Faults" | 서적 | 전압 글리칭 이론과 exploitation 연결. fault primitive에서 실제 exploit으로 전환하는 방법론. |
| [무료] IP 카메라 해킹 발표: "Smart Home Device Hacking" (DEF CON / Black Hat 관련 발표) | 발표/영상 | IP 카메라 보안 분석 사례. U-Boot 우회, 펌웨어 추출, 인증 우회 시나리오. |

---

## 4. PE204 부트 로그 분석

PE204의 T31L은 전원 인가 후 다음 순서로 부팅한다. UART ttyS1 115200 baud로 아래와 같은 로그가 출력된다:

```
U-Boot SPL 2013.07 (...)
Timer init
CLK stop
...
U-Boot 2013.07 (...)
...
Hit any key to stop autoboot:  0    <-- 글리치 포인트 1: autoboot 우회
                                        이 시점에서 글리치를 주입하면
                                        autoboot countdown 체크를 건너뛰어
                                        U-Boot shell 진입 가능성

...
Loading kernel image ...
Verifying Checksum ... OK            <-- 글리치 포인트 2: checksum 우회
                                        이 시점에서 글리치를 주입하면
                                        변조된 커널 이미지의 checksum
                                        검증을 통과시킬 수 있음

...
Starting kernel ...                  <-- 이 이후는 너무 늦음.
                                        커널이 이미 메모리에 로드되어
                                        실행을 시작한 상태이므로
                                        U-Boot 수준의 인증 우회 불가.
```

### 글리치 포인트 분석

| 포인트 | 위치 | 공략 목표 | 예상 윈도우 |
|--------|------|-----------|-------------|
| GP1: autoboot 우회 | "Hit any key to stop autoboot: 0" | autoboot countdown이 0에 도달하는 체크를 건너뛰어 U-Boot 인터랙티브 셸로 진입 | countdown 체크 로직 실행 시간 (수 ms) |
| GP2: checksum 우회 | "Verifying Checksum ... OK" | CRC/checksum 비교 결과의 분기 명령(beq/bne)을 건너뛰어 변조 이미지 부팅 허용 | checksum 계산 완료 ~ 분기 명령 (수 us ~ 수 ms) |

### 타이밍 측정 방법

1. UART 로그의 각 줄에 호스트 측 타임스탬프를 부착한다:
   ```bash
   # screen이나 minicom 대신 timestamp 가능한 도구 사용
   picocom -b 115200 /dev/ttyUSB0 | ts '[%Y-%m-%d %H:%M:%.S]'
   ```
2. "Hit any key" 출력 시점과 "Verifying Checksum" 출력 시점의 차이(ms)를 측정한다.
3. 전원 인가(IRLZ44N Gate HIGH) 시점부터 각 글리치 포인트까지의 절대 시간을 기록한다.
4. 이 시간을 AUTOGLITCH의 offset + ext_offset 파라미터로 변환한다.

---

## 5. 공략 Phase

### Phase A: Target Recon (1-2일)

**목표:** PE204 PCB의 물리적 구조를 파악하고, 글리칭에 필요한 접속점을 식별한다.

**수행 항목:**
1. PE204 PCB에서 주요 IC를 식별한다:
   - Ingenic T31L SoC (QFN 패키지, 가장 큰 IC)
   - XM25QH64C 8MB SPI flash (8-pin SOIC)
   - DDR 메모리 (64MB)
   - PMIC / voltage regulator (T31L core VCC 생성)
2. T31L 데이터시트(또는 OpenIPC/George Hilliard 참고 자료)에서 core VCC 핀 번호를 확인한다.
3. 멀티미터 도통 모드로 T31L VCC 핀에서 PCB 트레이스를 따라 전원 입력까지 추적한다.
4. T31L VCC 핀 근처의 디커플링 커패시터 위치를 기록한다 (사진 촬영 + PCB 맵 마킹).
5. UART 핀을 식별한다: ttyS1 TX/RX 패드 또는 헤더를 찾는다 (115200 baud).
6. GND 테스트 포인트를 확인한다.

**Target Preparation (HHH Ch 5 pp.247-250)**:

1. **Power plane 선택**: T31L의 데이터시트 또는 OpenIPC 자료에서 core VCC 핀을 확인. SoC에는 여러 전원 레일이 있을 수 있다 (core, I/O, DDR, analog). **코어 연산을 담당하는 VCC를 타깃**으로 선택. 멀티미터로 측정하여 3.3V인지 1.2V(core)인지 확인.
2. **VCC 접근점 식별**: SoC VCC 핀에 직접 접근이 어려우면(BGA 패키지), PMIC(전원관리 IC) 출력단 또는 디커플링 캡 패드를 접근점으로 사용. 디커플링 캡은 VCC와 GND에 직접 연결되어 있으므로 크라우바를 **캡 패드에 직접 납땜**하는 것이 가장 효과적 (HHH Ch 5 p.261).
3. **PMIC 주의**: T31L 보드에 PMIC가 있다면, 전원 모니터링 회로가 글리치를 감지하여 전원을 차단하거나 리셋할 수 있다. 이 경우 크라우바를 PMIC 출력이 아닌 **SoC VCC 핀에 더 가까운 지점**에 연결해야 PMIC 모니터링을 우회할 수 있다.

**검증:** PCB 맵(사진 또는 스케치)에 다음이 표기되어 있어야 한다:
- T31L SoC 위치 및 core VCC 핀 방향
- VCC 레일 경로 (PMIC -> 디커플링 캡 -> T31L VCC)
- 디커플링 커패시터 위치 (용량 추정: 100nF/10uF 등)
- UART TX/RX 패드 위치
- GND 접속점
- 크라우바 연결 후보 지점 (디커플링 캡 이후, SoC 핀에 가까운 위치가 이상적)

---

### Phase B: Boot Analysis (2-3일)

**목표:** T31L U-Boot 부트 시퀀스를 정밀 분석하여 글리치 타이밍 윈도우를 결정한다.

**수행 항목:**
1. UART를 PE204에 연결한다 (ttyS1, 115200 baud, 8N1).
2. PE204에 전원을 인가하고 전체 부트 로그를 캡처한다 (전원 인가 ~ Linux login prompt).
3. 부트 로그에서 주요 전환점을 식별한다:
   - SPL 시작 시점
   - U-Boot proper 시작 시점
   - "Hit any key to stop autoboot: 0" 시점
   - "Verifying Checksum ... OK" 시점
   - "Starting kernel ..." 시점
4. 각 이벤트 간 시간 간격을 측정한다 (타임스탬프 도구 사용).
5. GP1(autoboot 우회)과 GP2(checksum 우회) 각각의 타이밍 윈도우를 ms 단위로 기록한다.
6. AUTOGLITCH offset/ext_offset 파라미터 범위로 변환한다:
   - 전원 인가 ~ GP1: ext_offset 값 (us)
   - 전원 인가 ~ GP2: ext_offset 값 (us)
   - 각 윈도우 폭: offset sweep 범위 (us)

**검증:** 다음이 문서화되어 있어야 한다:
- 전체 부트 로그 (타임스탬프 포함)
- GP1, GP2 각각의 절대 시간 (전원 인가 기준, ms)
- 각 윈도우의 예상 폭 (ms)
- AUTOGLITCH 파라미터 변환 결과

---

### Phase C: Hardware Setup (1-2일)

**목표:** Module 05의 크라우바 회로를 PE204 VCC 레일에 연결하고, 크라우바를 통한 정상 부팅을 확인한다.

**수행 항목:**
1. `docs/hardware_setup_diagram.svg`의 배선을 PE204에 적용한다:
   - PSU 3.3V(V+) -> IRLZ44N Drain
   - IRLZ44N Source -> VCC_T31 레일 -> PE204 VCC
   - IRLML6344 Drain <- VCC_T31 레일
   - IRLML6344 Source -> GND
   - RPi GPIO 18(BCM) -> 1k ohm -> IRLML6344 Gate
   - RPi GPIO 23(BCM) -> 1k ohm -> IRLZ44N Gate (전원 스위치로 사용 시) 또는 직접 3.3V 연결
   - 각 MOSFET Gate에 10k ohm pull-down
2. UART 연결: PE204 UART TX -> RPi RX, PE204 UART RX <- RPi TX.
3. 공통 GND 연결: PSU GND, RPi GND, PE204 GND, 오실로스코프 GND 모두 공통 버스.
4. 오실로스코프 프로브 연결: CH1=VCC_T31 레일, CH2=GPIO_GLITCH 신호, CH3=UART TX.
5. PSU를 3.3V/0.5A OCP로 설정하고 출력을 켠다.
6. 크라우바 회로를 통해 PE204가 정상 부팅되는지 확인한다.

**배선 체크리스트 (HHH Ch 5 기반)**:

- [ ] 크라우바 MOSFET → VCC 패드 와이어 **5cm 이하**
- [ ] GND 와이어도 **최대한 짧고 굵게**
- [ ] 납땜 포인트에 **핫글루 고정** (진동/이동으로 떨어짐 방지)
- [ ] 디커플링 캡 제거 여부 결정 (Module 05 "디커플링 캡 전략" 참조)
  - 글리치 효과가 약하면 캡 제거 시도
  - 캡 제거 시 하나씩, 매번 정상 부팅 확인
- [ ] **수정 후 정상 부팅 확인** — 크라우바 회로를 통해 PE204가 이전과 동일한 부트 로그를 출력하는지 반드시 확인. 부팅 실패 시 모든 수정을 되돌리고 원인 분석
- [ ] 오실로스코프 프로브 연결 (CH1=VCC_T31, CH2=GPIO_GLITCH)

**검증:**
- 크라우바 회로를 통한 전원 경로에서 PE204가 정상 부팅한다 (전체 부트 로그가 Phase B와 동일).
- 오실로스코프 CH1에서 VCC_T31이 안정적 3.3V를 표시한다 (글리치 미인가 상태).
- UART 통신이 정상 동작한다 (부트 로그 수신 가능).
- PSU 전류가 PE204 정상 동작 범위 내에 있다.
- **크라우바를 통과하더라도 부트 로그에 이상이 없어야 한다.** 이상이 있으면 배선, GND, PSU 설정을 재점검한다.

---

### Phase D: First Glitch (3-5일)

**목표:** PE204에 첫 글리치를 주입하고, 부트 로그에서 정상과 다른 출력을 최소 1회 관측한다.

**Big-to-Small 초기 검증 (HHH Ch 5 권장)**:

실제 PE204에 첫 글리치를 시도하기 전에, 글리치 하드웨어가 타깃에 영향을 줄 수 있는지 먼저 확인:

1. **width 50µs로 설정**하고 부트 시퀀스 중 아무 시점에나 글리치 주입
2. PE204가 **리셋되면** → 글리치가 T31L VCC에 실제로 영향을 줌, 하드웨어 정상
3. PE204가 **정상 부팅하면** → 글리치가 타깃에 도달하지 않음:
   - 디커플링 캡이 글리치를 흡수 중 → 캡 제거 시도
   - 와이어가 너무 김 → 단축
   - MOSFET이 완전히 도통되지 않음 → Gate 전압 확인
4. 리셋을 확인한 후, width를 줄여가며 (50 → 20 → 10 → 5 → 1µs) 정확한 글리치 포인트(GP1, GP2)에서 fault를 탐색

**수행 항목:**
1. PE204 target config를 작성한다 (기존 `stm32f3` 기반으로 수정):
   ```yaml
   # configs/targets/pe204.yaml
   target:
     type: pe204
     port: /dev/ttyUSB0     # PE204 UART
     baudrate: 115200
     timeout: 5.0           # 부트 시간이 길 수 있으므로 여유 있게
   ```
2. AUTOGLITCH 온보딩을 수행한다:
   ```bash
   python -m src.cli detect-hardware --target pe204 --serial-port /dev/ttyUSB0
   python -m src.cli setup-hardware --target pe204 --serial-port /dev/ttyUSB0 --force
   python -m src.cli doctor-hardware --target pe204
   ```
3. Preflight를 수행한다:
   ```bash
   python -m src.cli hil-preflight --target pe204
   ```
4. 수동 single glitch를 시도한다: Phase B에서 식별한 GP1 또는 GP2 시점에 글리치를 주입한다.
   - RPi에서 수동 스크립트로 글리치를 인가한다.
   - 오실로스코프에서 파형을 캡처한다.
   - UART 로그에서 변화를 관찰한다.
5. width를 5, 10, 20, 50us로 변경하며 반복한다.

**검증:**
- 글리치 후 부트 로그에 정상과 다른 출력이 **최소 1회** 관측된다. 예시:
  - 부트 로그가 중간에 멈춤 (crash)
  - "Verifying Checksum" 이후 "Bad Data CRC" 대신 계속 진행 (checksum bypass 후보)
  - 부트 순서가 변경됨
  - 알 수 없는 문자열 출력 (data corruption)
  - 아무 출력 없이 리셋 (reset -- 이것도 글리치가 효과는 있다는 의미)
- 오실로스코프에서 글리치 파형이 CH1에 기록된다.

---

### Phase E: Automated Campaign (1-2주)

**목표:** AUTOGLITCH 자동화 캠페인으로 대량 trial을 실행하고, non-NORMAL/non-RESET fault class를 최소 1개 관측한다.

**수행 항목:**
1. PE204 config의 glitch parameter 범위를 Phase B/D 결과로 제한한다:
   ```yaml
   glitch:
     parameters:
       width:
         min: 1.0
         max: 50.0
         step: 0.5
       offset:
         min: 0.0       # Phase B 인증 윈도우 시작
         max: 50.0      # Phase B 인증 윈도우 종료
       ext_offset:
         min: <GP_start_us>    # Phase B에서 측정한 값
         max: <GP_end_us>      # Phase B에서 측정한 값
   ```
2. 첫 캠페인을 실행한다:
   ```bash
   python -m src.cli run \
     --target pe204 \
     --require-preflight \
     --trials 1000
   ```
3. Campaign summary를 분석한다:
   ```bash
   python -m src.cli report
   ```
4. Fault class 분포를 확인한다:
   - `normal`: 글리치가 효과 없음
   - `reset`: 글리치가 너무 강해서 리셋
   - `crash`, `instruction_skip`, `data_corruption`, `auth_bypass`: 유효한 fault
5. 유효한 fault가 관측되면 해당 파라미터 범위를 좁혀서 추가 캠페인을 실행한다.
6. Random exploration 후 Bayesian optimization으로 전환되었는지 확인한다 (n_initial=50 이후).
7. 선택사항: RL 백엔드로 전환하여 장기 학습을 시도한다:
   ```bash
   python -m src.cli train-rl --target pe204 --rl-backend sb3 --steps 10000
   ```

**검증:**
- 1000 trial 캠페인에서 non-NORMAL, non-RESET fault class가 **최소 1개** 관측된다.
- Campaign summary JSON에서 fault class 분포가 기록된다.
- 100% RESET인 경우 대응 (아래 체크포인트 Q3 참조):
  - width를 줄인다 (50us -> 10us -> 5us -> 1us).
  - voltage 파라미터를 약하게 조정한다.
  - offset/ext_offset 범위를 재조정한다.
  - 디커플링 캡 **제거**하여 글리치가 SoC에 더 효과적으로 전달되도록 함. 100% RESET은 글리치가 너무 강한 것이므로 **width를 줄이는 것이 우선**, 그래도 안 되면 캡을 일부 **다시 장착**하여 글리치를 완화.

---

### Phase F: Exploitation (ongoing)

**목표:** 재현 가능한 fault primitive를 확보하고 증거 패키지를 구성한다.

**수행 항목:**
1. Phase E에서 발견된 유효 fault의 파라미터 조합을 분석한다.
2. `auth_bypass` 또는 `instruction_skip` fault class의 파라미터 조합을 중심으로 집중 탐색한다:
   ```bash
   # 범위를 좁혀서 밀도 높은 탐색
   python -m src.cli run \
     --target pe204 \
     --require-preflight \
     --trials 500
   ```
3. 재현성을 확인한다: 동일 파라미터로 10회 실행하여 3회 이상 동일 결과가 나오는지 확인한다.
4. 증거 패키지(evidence pack)를 구성한다:
   - Artifact bundle: `experiments/results/bundles/<id>/` 아래 자동 생성
   - 오실로스코프 파형 스크린샷: 글리치 성공 시 CH1/CH2/CH3 파형
   - PCB 배선 사진: 크라우바 연결 상태
   - 부트 로그: 정상 부트 vs 글리치 성공 부트 비교
   - Campaign summary JSON
   - Run manifest JSON (config hash, plugin snapshot 포함)
5. Soak test로 장시간 안정성을 검증한다:
   ```bash
   python -m src.cli soak \
     --target pe204 \
     --require-preflight \
     --duration-minutes 120 \
     --batch-trials 200
   ```

**검증:**
- 재현 가능한 fault primitive 확보: 동일 파라미터 10회 중 **3회 이상 성공** (30% 이상 성공률).
- 증거 패키지에 다음이 포함된다:
  - 글리치 성공 파라미터 (width, offset, ext_offset, voltage, repeat)
  - 성공 시 부트 로그 전문
  - 오실로스코프 파형 캡처
  - Campaign summary 및 run manifest
  - PCB 배선 사진

---

## 6. 체크포인트

**Q1:** "T31L core VCC를 어떻게 찾았는가?"

> **A:** 세 가지를 조합한다. (1) Ingenic T31L 데이터시트(또는 OpenIPC/George Hilliard 참고 자료)에서 VCC core 핀 번호를 확인한다. (2) 멀티미터 도통 모드로 해당 핀에서 PCB 트레이스를 따라 PMIC/voltage regulator 출력까지 추적한다. (3) 전원 인가 상태에서 DC 전압 모드로 해당 핀의 전압을 측정하여 예상 core voltage(1.0-1.2V 또는 3.3V, SoC 구성에 따라 상이)와 일치하는지 확인한다. T31L은 다수의 VCC 핀을 가질 수 있으므로(core, I/O, PLL 등), 각 전원 도메인을 구분하여 기록해야 한다. 크라우바는 가장 효과적인 전원 도메인(보통 core VCC)에 연결한다.

**Q2:** "글리치 offset 범위를 어떻게 결정하는가?"

> **A:** Phase B에서 측정한 부트 로그 타임스탬프를 기반으로 한다. 전원 인가(IRLZ44N Gate HIGH) 시점을 T=0으로 설정하고, 각 글리치 포인트(GP1: autoboot, GP2: checksum)까지의 시간을 ms 단위로 측정한다. 이 절대 시간을 AUTOGLITCH의 ext_offset(us 단위)으로 변환한다. 예를 들어 GP2가 전원 인가 후 2.5초에 발생하면, ext_offset 범위를 2,400,000-2,600,000 us로 설정하고 offset을 0-50us로 설정하여 해당 구간 내 미세 타이밍을 탐색한다. `rpi_glitch_bridge`의 max_offset_us=5,000,000(5초)이므로 대부분의 부트 이벤트를 커버할 수 있다. 실제로는 윈도우 전후 +-10% 여유를 두어 약간 넓게 탐색하는 것이 좋다.

**Q3:** "1000 trials에서 100% RESET이면 어떻게 대응하는가?"

> **A:** 모든 trial이 reset이라는 것은 글리치가 타깃에 도달하고 있지만 너무 강하다는 의미다. 순서대로 조정한다: (1) **width를 줄인다** -- 50us에서 시작했다면 10us, 5us, 1us로 단계적으로 줄인다. 글리치가 너무 길면 SoC가 즉시 리셋된다. width 감소가 최우선이다. (2) **voltage 파라미터를 약하게 조정한다** -- 크라우바 글리칭에서는 voltage 파라미터보다 width가 직접적이지만, 설정 가능하면 조정한다. (3) **1us에서도 100% RESET이 계속되면** 글리치 펄스 형태가 여전히 과도하게 공격적인 것이므로, 디커플링 캡을 일부 **다시 장착**하여 글리치를 완화한다 -- 캡이 글리치를 부분적으로 흡수하여 reset 대신 partial fault를 유도할 수 있다. (4) **반응이 전혀 없는 경우(100% NORMAL)** 에는 반대로 디커플링 캡을 **제거**하여 글리치가 SoC에 더 효과적으로 전달되도록 한다. (5) **offset/ext_offset 범위를 재조정한다** -- Phase B의 타이밍 측정이 부정확하여 인증 윈도우를 놓치고 있을 수 있다. 타임스탬프를 재측정하고 범위를 넓힌다.

---

## 7. 예상 소요 시간

| Phase | 소요 | 누적 |
|-------|------|------|
| Phase A: Target Recon | 1-2일 | 1-2일 |
| Phase B: Boot Analysis | 2-3일 | 3-5일 |
| Phase C: Hardware Setup | 1-2일 | 4-7일 |
| Phase D: First Glitch | 3-5일 | 7-12일 |
| Phase E: Automated Campaign | 7-14일 | 14-26일 |
| Phase F: Exploitation | ongoing | -- |
| **총 예상 소요 (Phase A-E)** | **3-4주** | |

---

## 8. 스킵 조건

없음. 이 모듈은 최종 목표 모듈이다.

---

## 9. 다음 단계

PE204 공략을 완료하거나 안정적 fault primitive를 확보한 이후 확장할 수 있는 방향:

### ChipWhisperer 백엔드 전환
RPi GPIO 브리지의 타이밍 정밀도에 한계가 있다면 ChipWhisperer 백엔드로 전환하여 ns 단위 제어를 확보한다. AUTOGLITCH는 `chipwhisperer-hardware` adapter를 지원한다:
```bash
python -m src.cli detect-hardware --hardware chipwhisperer-hardware --target pe204
python -m src.cli setup-hardware --hardware chipwhisperer-hardware --target pe204 --force
python -m src.cli run --hardware chipwhisperer-hardware --target pe204 --trials 1000
```

### 다른 타깃으로 확장
PE204에서 확립한 공략 방법론을 다른 타깃에 적용한다:
- **STM32 (ARM Cortex-M)**: `configs/targets/stm32f3.yaml` -- repo 기본 타깃. ARM vs MIPS 비교 실험.
- **ESP32 (Xtensa/RISC-V)**: `configs/targets/esp32.yaml` -- Wi-Fi/BT SoC. Secure Boot 우회 연구.
- 각 타깃에 대해 Phase A-F를 반복하되, Phase B의 부트 시퀀스 분석이 핵심 차별 요소가 된다.

### AUTOGLITCH 벤치마크 수행
공략 방법론의 효율성을 정량적으로 비교한다:
```bash
python -m src.cli benchmark \
  --target pe204 \
  --algorithms bayesian,rl \
  --backends mock,serial-json-hardware \
  --runs 3 \
  --trials 500 \
  --benchmark-id bm_pe204_v1 \
  --benchmark-task det_fault \
  --operator <name> \
  --board-id pe204_unit1 \
  --session-id <date>
```
산출물: `benchmark_*.json`, `comparison_*.json`으로 알고리즘/백엔드 간 성능 비교.

### 논문 작성
PE204 공략 결과를 학술 논문 또는 기술 보고서로 정리한다:
- 재현 가능한 fault primitive의 파라미터, 성공률, 필요 trial 수
- Bayesian optimization vs RL vs random search 효율 비교 (벤치마크 데이터)
- 크라우바 회로 설계와 디커플링 캡의 영향 분석
- AUTOGLITCH 프레임워크의 closed-loop 자동화 효과

---

## 10. 다음 모듈

없음. 이 모듈이 현재 로드맵의 최종 목표다.

이전 모듈: [Module 05: 전압 글리칭 실전](05_voltage_glitching.md)
