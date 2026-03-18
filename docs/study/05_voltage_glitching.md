# Module 05: 전압 글리칭 실전

> 예상 소요: 3-4주 (장비 구매/배송 포함)

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

1. IRLML6344 + IRLZ44N 크라우바 회로를 브레드보드에 조립할 수 있다.
2. RPi GPIO로 글리치(BCM 18)/리셋(BCM 23)/트리거(BCM 24) 핀을 제어할 수 있다.
3. Rigol DS1054Z로 글리치 파형을 캡처하고 width/depth를 측정할 수 있다.
4. KORAD KA3005D에서 안정적 3.3V 출력 + OCP 전류 제한을 설정할 수 있다.
5. AUTOGLITCH의 `rpi_glitch_bridge`로 자동화된 글리칭 캠페인을 실행할 수 있다.

---

## 2. 핵심 개념 테이블

| 개념 | 설명 | PE204 공략 관련성 |
|------|------|-------------------|
| **Crowbar circuit assembly** | IRLML6344 N-ch MOSFET의 Drain을 VCC_T31 전원 레일에, Source를 GND에 연결한다. Gate에 펄스가 인가되면 Drain-Source가 도통되어 전원 레일이 순간적으로 GND에 단락된다. 별도로 IRLZ44N이 전원 스위치 역할을 하여 PSU 3.3V와 VCC_T31 레일 사이에서 타깃 전원 on/off를 제어한다. Gate 직렬 1k ohm 저항은 Pi GPIO 보호 및 스위칭 속도 제어, 10k ohm pull-down은 idle 시 MOSFET OFF 보장. 전체 배선은 `docs/hardware_setup_diagram.svg` 참조. | PE204의 T31L SoC VCC 레일에 크라우바를 연결하여 부트 시퀀스 중 인증 체크 시점에 전압 강하를 유발한다. IRLML6344의 Vgs(th) 0.8V, Rds(on) 29m ohm 특성 덕분에 3.3V GPIO로 직접 구동 가능하고 짧은 단락 경로를 형성한다. |
| **Oscilloscope probing** | Rigol DS1054Z 3채널 구성: CH1=VCC_T31 전원 레일(글리치 파형), CH2=GPIO_GLITCH 신호(타이밍 기준), CH3=UART TX(부트 로그 직렬 출력). Single-shot trigger를 CH2 rising edge에 설정하면 글리치 이벤트를 정확히 캡처할 수 있다. 10x 프로브를 사용하여 회로 부하를 최소화한다. | T31L 부트 중 글리치가 VCC 레일에 실제로 어떤 파형을 만드는지 관측한다. 전압 강하 깊이(depth), 강하 지속 시간(width), 복구 시간을 정량적으로 측정하여 파라미터 튜닝의 근거로 삼는다. CH3의 UART 로그와 CH1 파형을 시간축으로 대조하면 글리치가 부트 시퀀스의 어느 시점에 도달했는지 확인할 수 있다. |
| **PSU current limit (OCP)** | KORAD KA3005D의 OCP(Over-Current Protection) 기능으로 출력 전류를 제한한다. 크라우바 단락 시 PSU에서 과전류가 흐를 수 있으므로, 타깃의 정상 동작 전류보다 약간 높은 값으로 OCP를 설정하여 장비를 보호한다. 3.3V/0.5A 설정이 T31L 기반 카메라 보드의 시작점. 멀티미터로 출력 전압이 3.30V +-0.05V 범위에 안정적으로 유지되는지 확인한다. | PE204가 과전류로 인한 물리적 손상을 입는 것을 방지한다. 크라우바가 동작할 때 PSU에서 순간적으로 큰 전류가 흐를 수 있는데, OCP가 이를 제한하여 IRLZ44N/IRLML6344 MOSFET과 타깃 보드를 보호한다. AUTOGLITCH `safety` 설정(width_max: 50us, voltage_abs_max: 1.0)과 함께 이중 보호 체계를 구성한다. |
| **rpi_glitch_bridge** | `src/tools/rpi_glitch_bridge.py`가 구현하는 Raspberry Pi GPIO 브리지. Host PC의 AUTOGLITCH CLI가 serial port를 통해 JSONL 명령을 전송하면, 브리지가 이를 GPIO 펄스로 변환한다. 프로토콜은 `autoglitch.v1`이며 `hello`, `capabilities`, `health`, `execute`, `reset`, `trigger` 명령을 지원한다. `RPiBridgeConfig`의 기본값: glitch_pin=18(BCM), reset_pin=23, trigger_out_pin=24, control_baudrate=115200, max_width_us=5000, max_offset_us=5,000,000, max_repeat=128, reset_pulse_ms=20. | AUTOGLITCH closed-loop pipeline의 Hardware.execute() 단계를 담당한다. Optimizer가 제안한 width/offset/voltage/repeat/ext_offset 파라미터를 받아 GPIO 펄스로 변환하고, target UART 응답을 수집하여 Observer에게 전달한다. PE204 공략 시 이 브리지가 실시간으로 수천 회의 글리치 trial을 자동으로 실행한다. |
| **AUTOGLITCH HIL workflow** | 실장비(Hardware-In-the-Loop) 온보딩 순서: `detect-hardware` (장비 감지, capability 확인) -> `setup-hardware` (로컬 바인딩 `configs/local/hardware.yaml` 생성) -> `doctor-hardware` (상태 진단, healthcheck) -> `hil-preflight` (timeout/reset/latency 기준 검증) -> `run` (캠페인 실행). `--require-preflight` 플래그로 preflight 통과를 강제할 수 있다. Preflight 기본 기준: max_timeout_rate 0.05, max_reset_rate 0.10, max_p95_latency_s 0.50. | PE204를 AUTOGLITCH에 연결한 후 첫 실행 전까지의 전체 검증 절차다. detect에서 `serial-json-hardware` adapter가 high-confidence로 잡히고, capabilities에 `glitch.execute`, `target.reset`, `target.trigger`, `healthcheck`가 포함되어야 한다. doctor에서 `ok`가 나와야 캠페인 실행이 가능하다. |

---

## 3. 필수 자료

### 저장소 내부 문서

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] `docs/hardware_setup_diagram.svg` | 회로도 | PE204 전압 글리칭 전체 배선도. PSU -> IRLZ44N -> VCC_T31 -> PE204 전원 경로, IRLML6344 크라우바 경로, RPi GPIO 핀 배정, 오실로스코프 프로브 위치, 공통 GND 버스 구성이 모두 표기되어 있다. 조립 시 이 다이어그램을 그대로 따른다. |
| [무료] `docs/HARDWARE_BOM.md` | 부품 목록 | BOM A(최소 실사용형)와 BOM B(연구실용) 구성. RPi 5, KORAD KA3005D, Rigol DS1054Z, IRLML6344, IRLZ44N, 1k/10k 저항, 점퍼선 등 전체 구매 목록. 구매 우선순위와 배선 역할 테이블 포함. |
| [무료] `docs/REAL_HARDWARE_CHECKLIST.md` | 운영 체크리스트 | 배선 확인 -> detect -> setup -> doctor -> preflight -> 첫 실행 -> soak -> RC 검증까지 순서대로 따라가는 체크리스트. 실패 시 중단 기준과 최종 승인 메모 양식 포함. |
| [무료] `docs/SAFETY.md` | 안전 정책 | SafetyController 제한값(width_min/max, voltage_abs_max, min_cooldown_s 등), sanitize_params() 클램핑, pre_trial/post_trial 검사, RecoveryExecutor retry/circuit breaker 정책. |
| [무료] `docs/RUNBOOK.md` | 운영 가이드 | detect-hardware에서 benchmark까지 전체 CLI 명령 레퍼런스. typed serial vs legacy serial 설명, RPi GPIO bridge 실행 명령, soak/queue 운영법, 산출물 목록. |
| [무료] `src/tools/rpi_glitch_bridge.py` 소스 코드 | Python | GPIOBackend protocol, RPiBridgeConfig dataclass(핀 번호, 타이밍 파라미터), RPiGlitchController(handle_line, run_glitch, reset_target), autoglitch.v1 JSONL 프로토콜 구현 전체. |

### 외부 자료

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] SEC Consult "SECGlitcher Part 1" 블로그 | 웹 | 실전 전압 글리칭 배선 참고. 크라우바 회로 구성, 오실로스코프 프로빙, 글리치 파형 해석 사례. |
| [무료] ChipWhisperer Fault 101 Lab (chipwhisperer.readthedocs.io) | 튜토리얼 | 전압 글리칭 이론과 실습. glitch width/offset 개념, clock 대비 voltage glitching 장단점 비교. |
| [무료] Rigol DS1054Z User Manual, Ch 5 "Trigger", Ch 6 "Waveform Capture" | PDF 매뉴얼 | Single-shot trigger 설정, edge trigger 조건, 파형 저장/내보내기 방법. |
| [무료] KORAD KA3005D Manual, "OCP Setting" / "SCPI Commands" 섹션 | PDF 매뉴얼 | OCP 설정 절차, 전면 패널 조작법, SCPI 원격 제어 명령(자동화 확장 시 참고). |
| [유료] The Hardware Hacking Handbook, Ch 7 "Voltage Fault Injection" (pp.181-220) | 서적 | 전압 글리칭 이론적 배경, crowbar 회로 설계 근거, MOSFET 선정 기준, 실패 모드 분석. |
| [무료 대안] Colin O'Flynn "Introduction to Fault Injection" (YouTube, ~45min) | 영상 | ChipWhisperer 개발자의 fault injection 개론 강의. 이론 + 데모. |

---

## 4. 실습 과제

### 실습 1: PSU 설정 및 검증

**시나리오:** KORAD KA3005D를 PE204 전원 공급용으로 설정한다. 타깃에 연결하기 전에 PSU 출력이 안정적인지 단독으로 검증한다.

**절차:**
1. KA3005D 출력을 OFF 상태에서 전압 3.3V, 전류 제한 0.5A로 설정한다.
2. OCP(Over-Current Protection)를 활성화한다.
3. 출력을 ON으로 켠다.
4. 멀티미터를 DC 전압 모드로 설정하고 PSU 출력 단자(V+, GND)에 프로브를 접촉한다.
5. 전압을 읽고 기록한다.
6. 5분간 방치 후 재측정하여 안정성을 확인한다.

**예상 결과:**
- 멀티미터 표시: 3.30V +-0.05V 범위 내 안정.
- 5분 후 재측정에서도 동일 범위 유지.
- 부하 없이 OCP가 트립되지 않는다.

**검증 방법:**
- 멀티미터 측정값이 3.25V-3.35V 범위인지 확인한다.
- 5분 전후 측정값의 차이가 0.02V 이내인지 확인한다.
- PSU 디스플레이 전류값이 무부하 시 ~0A를 표시하는지 확인한다.

---

### 실습 2: 크라우바 회로 조립

**시나리오:** `docs/hardware_setup_diagram.svg`를 참조하여 브레드보드에 IRLZ44N(전원 스위치) + IRLML6344(크라우바) 회로를 조립한다. 타깃은 아직 연결하지 않는다.

**절차:**
1. IRLZ44N 연결: Drain <- PSU 3.3V(V+), Source -> 브레드보드 VCC_T31 레일, Gate <- 1k ohm 직렬 저항 <- RPi GPIO_POWER 핀 위치(아직 미연결), Gate -> 10k ohm pull-down -> GND.
2. IRLML6344 연결: Drain <- VCC_T31 레일, Source -> GND, Gate <- 1k ohm 직렬 저항 <- RPi GPIO_GLITCH 핀 위치(아직 미연결), Gate -> 10k ohm pull-down -> GND.
3. 공통 GND 버스 구성: PSU GND, IRLML6344 Source GND, VCC_T31 레일 GND를 모두 하나의 GND 레일로 연결한다.
4. 멀티미터 도통 모드로 모든 GND 연결의 도통을 확인한다.

**예상 결과:**
- 모든 GND 포인트 간 도통(저항 < 1 ohm).
- Gate에 pull-down 연결 확인: Gate-GND 간 약 10k ohm 측정.
- IRLZ44N Gate를 수동으로 3.3V에 접촉하면 Drain-Source 도통 (Rds < 1 ohm).
- IRLML6344 Gate를 수동으로 3.3V에 접촉하면 Drain-Source 도통 (Rds < 1 ohm).
- Gate 미접촉 시 두 MOSFET 모두 Drain-Source 비도통.

**검증 방법:**
- 멀티미터로 MOSFET Gate에 3.3V 인가 전/후 Drain-Source 저항을 측정한다. ON 시 < 1 ohm, OFF 시 개방(OL).
- VCC_T31 레일에 PSU 3.3V가 전달되는지 확인한다: IRLZ44N Gate를 3.3V에 접촉 -> VCC_T31 레일에서 3.3V 측정.

#### 배선 실전 팁 (HHH Ch 5)

- **와이어 길이**: 크라우바 MOSFET에서 타깃 VCC까지의 와이어는 **5cm 이하**로 유지. 긴 와이어 = 높은 인덕턴스 = 글리치 펄스의 rise/fall time 증가 = 파형 왜곡. (HHH Ch 5 p.268)
- **와이어 고정**: 납땜 포인트가 쉽게 떨어지므로 **핫글루(hot melt glue)**로 고정 권장. 에폭시도 가능하지만 제거가 어려움. (HHH Ch 5 p.268)
- **Pogo pin 대안**: 납땜이 어려운 경우 pogo pin(spring-loaded contact)으로 VCC 패드에 접촉 가능. 이동이 자유롭지 않은 단점 있음.
- **GND 경로**: 크라우바 MOSFET의 Source-GND 경로도 최대한 짧고 굵게. 이 경로의 임피던스가 글리치 깊이에 직접 영향.

---

### 디커플링 캡 전략 (HHH Ch 5 Target Preparation)

디커플링 커패시터는 VCC와 GND 사이에 배치되어 전압 변동을 흡수한다. 이것이 글리치도 흡수하므로, **글리치 효과를 극대화하려면 디커플링 캡을 선택적으로 제거**해야 한다.

**제거 절차** (HHH Ch 5 p.249 기반):

1. PCB에서 타깃 SoC VCC 핀 근처의 디커플링 캡을 모두 식별하고 위치를 기록
2. **가장 큰 용량부터** 제거 시작 (100µF -> 10µF -> 1µF 순서)
3. 캡을 하나 제거할 때마다 **정상 부팅 테스트** 수행
4. 칩이 동작을 멈추면 -> **마지막 제거한 캡을 다시 장착**
5. 최종적으로 ceramic 캡(100nF~1µF)만 남긴 상태에서 글리치 테스트
6. 글리치 성공 파라미터를 찾은 후, 안정성을 위해 캡을 하나씩 다시 추가하며 성공률 변화 관찰

**PE204 적용**:
- T31L SoC 주변의 디커플링 캡 위치는 Module 06 Phase A에서 식별
- 캡 제거 없이도 크라우바가 동작할 수 있음 (캡 용량이 작은 경우)
- 글리치가 관측되지 않거나 100% RESET만 나오면 캡 제거를 시도

**주의**: 캡 제거 시 **인두(soldering iron)**와 **핀셋** 필요. 제거한 캡은 잃어버리지 않도록 보관.

---

### 실습 3: 오실로스코프 글리치 파형 관측

**시나리오:** RPi GPIO에서 IRLML6344 Gate로 100us 펄스를 발생시키고, Rigol DS1054Z로 VCC_T31 레일의 전압 강하 파형을 캡처한다.

**절차:**
1. 실습 2의 회로에 PSU 3.3V를 인가한다. IRLZ44N Gate를 3.3V에 연결하여 전원 레일을 활성화한다.
2. VCC_T31 레일에 부하 저항(100-330 ohm)을 연결하여 실제 전류 소모를 시뮬레이션한다.
3. 오실로스코프 설정:
   - CH1 프로브(10x)를 VCC_T31 레일에 연결한다.
   - CH2 프로브(10x)를 GPIO_GLITCH 신호선(IRLML6344 Gate 직전 1k ohm 이전)에 연결한다.
   - GND 클립을 공통 GND 버스에 연결한다.
   - Trigger: CH2, rising edge, single-shot 모드.
   - Timebase: 50us/div 정도로 시작한다.
   - CH1 수직축: 1V/div, offset 0V.
4. RPi에서 GPIO 18(BCM)을 100us 동안 HIGH로 설정하는 스크립트를 실행한다:
   ```python
   import RPi.GPIO as GPIO
   import time
   GPIO.setmode(GPIO.BCM)
   GPIO.setup(18, GPIO.OUT, initial=GPIO.LOW)
   GPIO.output(18, GPIO.HIGH)
   time.sleep(100e-6)  # 100us
   GPIO.output(18, GPIO.LOW)
   GPIO.cleanup()
   ```
5. 오실로스코프에서 캡처된 파형을 확인한다.

**예상 결과:**
- CH2에서 100us 폭의 3.3V 펄스가 관측된다.
- CH1에서 VCC_T31 레일의 전압 강하가 관측된다: 3.3V에서 일시적으로 하강 후 복구.
- 강하 깊이는 부하 크기와 IRLML6344 Rds(on)에 따라 달라진다.

**검증 방법:**
- CH1 파형에서 다음을 측정하고 기록한다:
  - 전압 강하 깊이 (V_min): 정상 3.3V 대비 최저 전압.
  - 강하 지속 시간: 전압이 정상의 90% 이하인 구간.
  - 복구 시간: 전압이 정상의 95%로 돌아오는 데 걸리는 시간.
- CH2 펄스 폭이 ~100us인지 확인한다.
- 파형 스크린샷을 저장한다 (USB 또는 LAN 캡처).

#### Ringing 관찰 (HHH Ch 5 p.270)

크라우바 글리치 파형에서 VCC가 강하 후 복귀할 때 **정상 전압을 초과하는 스파이크(ringing/오버슈트)**가 발생한다. 예: 3.3V -> 2.0V 강하 -> **4.0V 스파이크** -> 3.3V 안정화. HHH의 RPi 크라우바 실험(Figure 5-20)에서는 1.2V -> 0.96V 강하 후 1.44V 스파이크가 관측되었다.

이 ringing이 **실제 fault의 원인일 수 있다** -- 전압 강하보다 오버슈트 스파이크가 setup/hold time 위반을 더 효과적으로 유발할 수 있음. 따라서:
- 오실로스코프에서 ringing의 피크 전압과 지속 시간을 기록
- ringing이 없으면 글리치 효과가 약할 수 있음 (와이어 길이/디커플링 캡 조정 필요)
- ringing이 과도하면 타깃 손상 위험 (width 축소)

#### Big-to-Small 글리치 검증법 (HHH Ch 5 p.270)

글리치 하드웨어가 정상 작동하는지 확인하는 가장 확실한 방법:

1. **의도적으로 긴 글리치** 주입 (예: 50µs 이상)
2. 타깃이 **리셋되면** -> 글리치가 실제로 VCC에 영향을 주고 있음을 확인
3. 리셋되지 않으면 -> 글리치가 타깃에 도달하지 않음 (배선/디커플링/MOSFET 문제)
4. 리셋을 확인한 후, width를 **점진적으로 줄이며** fault를 탐색 (50µs -> 20µs -> 10µs -> 5µs -> ...)

이 방법으로 "글리치가 안 들어가는 건지, 파라미터가 맞지 않는 건지" 구분할 수 있다.

---

### 실습 4: RPi bridge 연결 및 AUTOGLITCH 온보딩

**시나리오:** `rpi_glitch_bridge`를 RPi에서 실행하고, Host PC에서 AUTOGLITCH의 하드웨어 온보딩 시퀀스(detect -> setup -> doctor)를 수행한다.

**절차:**
1. RPi에서 bridge를 시작한다:
   ```bash
   python -m src.tools.rpi_glitch_bridge \
     --control-port /dev/ttyUSB0 \
     --glitch-pin 18 \
     --reset-pin 23 \
     --trigger-out-pin 24 \
     --active-high
   ```
2. Host PC에서 장비를 감지한다:
   ```bash
   python -m src.cli detect-hardware \
     --target stm32f3 \
     --serial-port /dev/ttyUSB0
   ```
3. 로컬 바인딩을 생성한다:
   ```bash
   python -m src.cli setup-hardware \
     --target stm32f3 \
     --serial-port /dev/ttyUSB0 \
     --force
   ```
4. 상태를 진단한다:
   ```bash
   python -m src.cli doctor-hardware --target stm32f3
   ```

**예상 결과:**
- detect 출력에서 `serial-json-hardware` adapter가 high-confidence match로 식별된다.
- capabilities 출력에 `glitch.execute`, `target.reset`, `target.trigger`, `healthcheck`가 포함된다.
- `configs/local/hardware.yaml` 파일이 생성된다.
- doctor 출력에서 상태가 `ok`.

**검증 방법:**
- detect 출력에서 `adapter_id: serial-json-hardware`, `protocol: autoglitch.v1`이 표시되는지 확인한다.
- `cat configs/local/hardware.yaml`로 바인딩 파일 내용을 확인한다.
- doctor 출력에서 `ok` 상태, stale binding 없음, healthcheck 성공을 확인한다.
- 문제 발생 시: 포트 점유 프로세스 확인(`lsof /dev/ttyUSB0`), bridge 재시작, 케이블/GND 재확인.

---

### 실습 5: AUTOGLITCH 자동 캠페인 실행

**시나리오:** AUTOGLITCH로 자동화된 글리칭 캠페인을 실행한다. mock 모드로 먼저 검증한 뒤, 실장비로 전환한다.

**절차:**
1. Mock 모드로 먼저 검증한다:
   ```bash
   python -m src.cli run --target stm32f3 --trials 50
   ```
2. 실장비로 preflight를 수행한다:
   ```bash
   python -m src.cli hil-preflight --target stm32f3
   ```
3. Preflight 통과 후 실장비 캠페인을 실행한다:
   ```bash
   python -m src.cli run \
     --target stm32f3 \
     --require-preflight \
     --trials 100
   ```
4. 결과를 확인한다:
   ```bash
   ls experiments/results/
   ```

**예상 결과:**
- Mock 실행: 크래시 없이 50 trial 완료, summary JSON 생성.
- Preflight: `valid == true`, timeout/reset/latency 기준 통과.
- 실장비 실행: 100 trial 완료, hardware disconnect/cleanup 정상.
- 산출물: `experiments/results/` 아래에 `campaign_*_<run_id>.json`, `manifest_<run_id>.json`, `experiments/logs/<run_id>.jsonl` 생성.

**검증 방법:**
- `experiments/results/campaign_*_<run_id>.json` 파일을 열어 trial 수, fault class 분포, 실행 시간을 확인한다.
- `experiments/results/manifest_<run_id>.json`에서 config hash, plugin snapshot이 기록되었는지 확인한다.
- 로그 파일 `experiments/logs/<run_id>.jsonl`에서 각 trial의 파라미터와 결과가 기록되었는지 확인한다.

---

### 실습 6: 파라미터 스윕 및 파형 비교

**시나리오:** 글리치 width를 1/5/10/50us로 변경하면서 오실로스코프로 VCC_T31 파형을 캡처하고, width와 전압 강하 깊이의 관계를 분석한다.

**절차:**
1. 실습 3의 오실로스코프 설정을 유지한다 (CH1=VCC_T31, CH2=GPIO_GLITCH, single-shot trigger).
2. RPi에서 width를 변경하며 수동 글리치를 실행한다:
   ```python
   import RPi.GPIO as GPIO
   import time
   GPIO.setmode(GPIO.BCM)
   GPIO.setup(18, GPIO.OUT, initial=GPIO.LOW)
   for width_us in [1, 5, 10, 50]:
       input(f"width={width_us}us 준비 완료. Scope single-shot 설정 후 Enter...")
       GPIO.output(18, GPIO.HIGH)
       time.sleep(width_us * 1e-6)
       GPIO.output(18, GPIO.LOW)
       input("파형 저장 후 Enter...")
   GPIO.cleanup()
   ```
3. 각 width에서 CH1 파형의 전압 강하 깊이(V_drop = 3.3V - V_min)를 측정한다.
4. 결과를 표로 정리한다.

**예상 결과:**

| width (us) | 예상 V_drop 경향 | 비고 |
|------------|-------------------|------|
| 1 | 작음 (< 0.5V) | 디커플링 캡이 보상 |
| 5 | 중간 | 가시적 강하 시작 |
| 10 | 큼 | 명확한 글리치 파형 |
| 50 | 매우 큼 | 레일 붕괴 수준, 리셋 가능 |

**검증 방법:**
- width 증가에 따라 V_drop이 단조 증가하는지 확인한다.
- 각 width별 파형 스크린샷 4장을 나란히 비교한다.
- 결과 표를 작성하여 width vs V_drop 관계를 기록한다.
- 50us에서 부하가 리셋되는지 관찰한다 (리셋 시 AUTOGLITCH safety 범위 내에서 동작 중임을 확인 -- `default.yaml`에서 width_max: 50.0).

---

## 5. 체크포인트

**Q1:** "글리치 깊이(depth)가 1V 이하이고 타깃에 영향을 주지 못하면 어떻게 조치하는가?"

> **A:** 세 가지를 순서대로 점검한다. (1) 타깃 SoC VCC 핀 근처의 디커플링 커패시터를 식별하고, 가능하다면 제거하거나 크라우바 MOSFET을 디커플링 캡 이후(SoC 핀에 더 가까운 쪽)에 연결한다. 디커플링 캡이 글리치 에너지를 흡수하여 전압 강하를 완화하기 때문이다. (2) IRLML6344를 VCC_T31 레일과 GND에 최대한 짧은 경로로 배치하여 기생 인덕턴스와 저항을 줄인다. 긴 점퍼선 대신 짧은 직접 연결을 사용한다. (3) GND 경로의 임피던스를 최소화한다. 크라우바 Source에서 타깃 GND까지의 경로가 짧고 굵은 도체로 연결되어야 한다. 공통 GND 버스의 접촉 불량도 확인한다.

**Q2:** "AUTOGLITCH `hil-preflight`에서 `timeout_rate > 0.05`가 나오면 무엇을 의미하는가?"

> **A:** 전체 probe trial 중 5% 이상이 응답 없이 timeout된 것이다. 기본 설정(`configs/default.yaml`)에서 `hardware.serial.preflight.max_timeout_rate: 0.05`이므로 이 기준을 초과하면 preflight가 실패한다. 원인: (1) UART 배선 접촉 불량 -- TX/RX 점퍼선 연결 상태, 납땜 접점 확인. (2) Baud rate 불일치 -- bridge와 타깃 모두 115200으로 설정되었는지 확인(`control_baudrate`, `target_uart_baudrate`). (3) 공통 GND 미연결 -- RPi와 타깃 사이에 GND가 공유되지 않으면 UART 통신이 불안정해진다. (4) Bridge 프로세스 과부하 -- RPi CPU 사용률 확인. `--probe-trials` 수를 늘려 재시도하거나, `--max-timeout-rate`을 일시적으로 완화할 수 있으나 근본 원인 해결이 우선이다.

**Q3:** "오실로스코프 프로브를 10x가 아닌 1x로 사용하면 어떤 문제가 생기는가?"

> **A:** 1x 프로브의 입력 임피던스는 약 1M ohm이지만 입력 커패시턴스가 ~100pF로 높다. 10x 프로브는 입력 커패시턴스가 ~15pF로 낮다. 크라우바 글리칭에서 VCC_T31 레일의 전압 변화는 수십 us ~ 수백 ns 단위로 빠르게 발생하는데, 1x 프로브의 높은 커패시턴스가 이 고주파 성분을 감쇠시켜 파형을 왜곡한다. 결과적으로 실제보다 얕은 전압 강하, 느린 edge가 관측되어 글리치 파라미터 튜닝의 근거가 부정확해진다. 또한 1x 프로브가 회로에 추가 부하를 걸어 글리치 동작 자체를 변화시킬 수 있다(관측자 효과). 따라서 반드시 10x 프로브를 사용하고, 오실로스코프의 프로브 설정도 10x로 맞춰야 전압 축이 정확해진다.

**Q4:** "글리치 파형에서 VCC 강하 후 정상 전압을 초과하는 스파이크(ringing)가 보이면 어떻게 해석하는가?"

> **A:** 정상적인 현상이다. 크라우바 해제 시 전원 분배 네트워크의 인덕턴스/커패시턴스가 ringing을 유발한다. 이 ringing이 실제 fault의 원인일 수 있다 (HHH Ch 5). 피크 전압이 타깃의 absolute maximum rating을 초과하면 손상 위험이 있으므로 width를 줄이거나 와이어를 짧게 조정한다.

---

## 6. 예상 소요 시간

| 구간 | 소요 |
|------|------|
| 장비 구매/배송 | 1-2주 |
| PSU 설정 + 회로 조립 (실습 1-2) | 1-2일 |
| 오실로스코프 파형 관측 (실습 3) | 1일 |
| RPi bridge 연결 + AUTOGLITCH 온보딩 (실습 4) | 1-2일 |
| 자동 캠페인 실행 (실습 5) | 1일 |
| 파라미터 스윕 (실습 6) | 1일 |
| **총 예상 소요** | **3-4주** |

---

## 7. 스킵 조건

크라우바 회로로 글리치 파형을 오실로스코프에서 관측한 경험이 있으면 실습 1-3을 건너뛰고 [Module 06: PE204 (Ingenic T31L) 공략 가이드](06_pe204_attack.md)로 진행할 수 있다.

**단, AUTOGLITCH bridge 연결(실습 4, 5)은 반드시 수행해야 한다.** AUTOGLITCH의 HIL 온보딩 워크플로우와 `autoglitch.v1` 프로토콜은 범용 글리칭 경험과 무관한 프로젝트 고유 절차이기 때문이다.

---

## 8. 다음 모듈

[Module 06: PE204 (Ingenic T31L) 공략 가이드](06_pe204_attack.md) -- 실제 타깃에 대한 공격 프로젝트.
