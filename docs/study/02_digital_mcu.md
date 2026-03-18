# Module 02: 디지털 회로, MCU, 부트 프로세스

> 예상 소요: 2-3주

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

1. GPIO, UART, SPI 프로토콜의 차이를 전기적/논리적 수준에서 설명할 수 있다.
2. UART 통신을 RPi에서 설정하고 PE204의 부트 로그를 캡처할 수 있다.
3. MCU/SoC의 부트 시퀀스(ROM -> SPL -> U-Boot -> Kernel)를 단계별로 설명할 수 있다.
4. U-Boot의 역할과 autoboot 메커니즘, checksum 검증 과정을 이해한다.
5. Ingenic T31L의 MIPS XBurst 아키텍처 기본 특성(명령어 세트, 클럭, 파이프라인)을 안다.

---

## 2. 핵심 개념 테이블

| 개념 | 설명 | PE204 공략 관련성 |
|------|------|-------------------|
| **UART TX/RX** | Universal Asynchronous Receiver/Transmitter. 두 선(TX, RX)으로 비동기 직렬 통신을 수행한다. 시작 비트, 데이터 비트(보통 8), 정지 비트로 구성된 프레임을 사용하며, 양쪽이 동일한 baud rate로 설정되어야 한다. 클럭 선이 없으므로 비동기 방식이다. | PE204의 T31L은 ttyS1에서 **115200 baud**로 UART를 출력한다. RPi의 /dev/ttyAMA0와 교차 연결(Pi TX -> PE204 RX, Pi RX -> PE204 TX)하면 부트 로그를 실시간으로 수집할 수 있다. 이 부트 로그가 글리치 결과 관측의 핵심 채널이다. "Hit any key to stop autoboot" 메시지의 출현 시점이 글리치 타이밍 윈도우의 기준점이 된다. 구성도에서 Scope CH3가 UART TX 라인을 관측하는 이유도 이 타이밍 측정을 위해서다. |
| **부트 시퀀스 (ROM -> SPL -> U-Boot -> Kernel)** | 임베디드 시스템의 전원 투입 후 소프트웨어 실행 순서. (1) **Boot ROM**: SoC 내장 마스크 ROM, 변경 불가, SPI flash에서 다음 단계를 로드. (2) **SPL** (Secondary Program Loader): DRAM 초기화, 최소한의 하드웨어 설정. (3) **U-Boot**: 범용 부트로더, 환경 변수 관리, 커널 로딩, 무결성 검증. (4) **Kernel**: Linux 커널 시작, init 프로세스 실행. | PE204의 부트 시퀀스 각 단계는 **글리치 타이밍 윈도우**를 정의한다. 부트 로그에서 "U-Boot SPL 2013.07" 출력 시점이 SPL 완료, "Hit any key to stop autoboot" 시점이 U-Boot의 autoboot 카운트다운 시작, "Verifying Checksum ... OK" 시점이 커널 이미지 무결성 검증이다. **checksum 검증 순간에 글리치를 가하면 검증을 우회할 수 있다.** 이것이 voltage fault injection 공격의 핵심 목표다. |
| **GPIO** | General Purpose Input/Output. 마이크로컨트롤러/SoC의 범용 디지털 핀. 소프트웨어로 HIGH(3.3V 또는 5V)/LOW(0V) 출력을 제어하거나, 외부 신호를 입력으로 읽을 수 있다. RPi의 GPIO는 3.3V 로직이며, 핀당 최대 전류는 약 16mA이다. | RPi GPIO가 PE204 글리칭 셋업의 핵심 제어 인터페이스다. 구성도에서 **GPIO_POWER**는 IRLZ44N Gate를 구동하여 타깃 전원을 on/off하고, **GPIO_GLITCH**는 IRLML6344 Gate를 구동하여 크라우바 글리치를 트리거한다. `rpi_glitch_bridge.py`가 이 두 GPIO 핀을 us 단위로 제어하여 글리치 offset(전원 인가 후 글리치까지의 시간)과 width(글리치 지속 시간)를 조절한다. |
| **SPI Flash** | Serial Peripheral Interface 기반 NOR flash 메모리. 클럭(CLK), 데이터 입출력(MOSI/MISO), 칩 셀렉트(CS) 4선으로 통신한다. 임베디드 시스템에서 펌웨어, 부트로더, 커널 이미지, 파일시스템을 저장하는 비휘발성 저장소다. | PE204는 **XM25QH64C** (8MB SPI NOR flash)에 전체 펌웨어를 저장한다. Boot ROM이 SPI를 통해 SPL을 읽고, U-Boot가 다시 SPI에서 커널/rootfs를 로드한다. 글리칭 외의 대안적 접근으로 SPI flash를 직접 덤프/수정할 수도 있다(SPI flash programmer 사용). 하지만 이는 물리적 접근이 필요하고, 이 모듈의 범위를 벗어난다. SPI 프로토콜 자체를 이해하면 부트 과정에서 flash read 타이밍도 파악할 수 있다. |
| **Clock/Timing** | 디지털 시스템의 모든 동작은 클럭 사이클에 동기화된다. 클럭 주파수가 높을수록 한 사이클이 짧고, 글리치 타이밍의 정밀도 요구가 높아진다. 1 클럭 사이클 = 1/주파수 (초). | T31L SoC는 **1008MHz** (약 1GHz)로 동작한다. 1 클럭 사이클 = 약 **0.99ns**. 하나의 명령어가 1-수 사이클에 실행되므로, 특정 명령어(예: checksum 비교 분기문)를 타깃하려면 ns 단위 정밀도가 이상적이다. 그러나 RPi GPIO의 실제 토글 속도는 us 단위이므로, 단일 명령어를 정확히 타깃하기보다는 **시간 윈도우 기반 확률적 접근**을 사용한다. 글리치 offset과 width를 변경하며 수천 회 반복 시도하여 성공 조건을 탐색하는 것이 AUTOGLITCH의 Bayesian/RL optimizer가 하는 일이다. |

---

## 3. 필수 자료

### 영상

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] Ben Eater "How do serial (UART) ports work?" (17min) | 영상 | UART 프레임 구조(start bit, data bits, stop bit), baud rate 개념, 오실로스코프로 UART 파형 확인. 실습 1의 이론적 기반. |
| [무료] LiveOverflow "How a CPU works and Introduction to Assembler" | 영상 | CPU 명령어 실행 사이클, 프로그램 카운터, 분기 명령어. 글리치가 "왜" 작동하는지의 컴퓨터 아키텍처적 배경. |

### 문서/튜토리얼

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] Raspberry Pi UART 공식 문서 (raspberrypi.com/documentation) | 웹 문서 | RPi에서 /dev/ttyAMA0 활성화, config.txt 설정, minicom/screen 연결법. 실습 1, 2의 필수 참조. `enable_uart=1`, `dtoverlay=disable-bt` 설정 포함. |
| [무료] U-Boot Documentation -- SPL/TPL Boot (docs.u-boot.org) | 웹 문서 | SPL의 역할, U-Boot proper과의 관계, environment variables, autoboot 메커니즘. `bootdelay`, `bootcmd`, `verify=yes` 등 핵심 변수 설명. |
| [무료] minicom / screen 사용법 | 다수 웹 자료 | `minicom -D /dev/ttyAMA0 -b 115200` 또는 `screen /dev/ttyAMA0 115200` 사용법. 로그 캡처(`minicom --capturefile`), 종료 방법. |
| [무료] OpenIPC Wiki -- Ingenic T31 관련 페이지 (github.com/OpenIPC) | 위키 | Ingenic T31/T31L SoC 관련 커뮤니티 정보. MIPS XBurst 특성, GPIO 맵, 부트 모드, flash 레이아웃. PE204와 동일 계열 SoC를 사용하는 IP 카메라 프로젝트. |

### 서적

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [유료] The Hardware Hacking Handbook, Ch 3 "Identifying Components" (pp.43-72) | 서적 | PCB 위의 IC, 커넥터, 테스트 포인트 식별법. 데이터시트 검색 방법. PE204 PCB 분석의 기반. |
| [유료] The Hardware Hacking Handbook, Ch 5 "Debugging Interfaces" (pp.111-128, UART section) | 서적 | UART 핀 찾기, baud rate 자동 탐지, UART를 통한 쉘 접근. PE204의 ttyS1 UART 활용의 실전 가이드. |
| [무료 대안] UART 관련: "Hardware Hacking 101" 블로그 시리즈 (다수 존재) + Flashback Team UART 가이드 | 웹 가이드 | HHH Ch 5의 무료 대체. UART 핀 식별, 연결, 로그 캡처 실습. |

---

## 4. 실습 과제

### 실습 1: UART Loopback 테스트

**시나리오:** RPi의 UART가 정상 동작하는지 자체 테스트한다. TX와 RX를 직접 연결(loopback)하여 보낸 데이터가 그대로 돌아오는지 확인한다. PE204를 연결하기 전에 RPi 측 설정이 올바른지 검증하는 단계다.

**절차:**
1. RPi의 `/boot/config.txt`에 `enable_uart=1` 추가. Bluetooth overlay 비활성화 필요 시 `dtoverlay=disable-bt` 추가.
2. 재부팅 후 `/dev/ttyAMA0` 존재 확인: `ls -l /dev/ttyAMA0`
3. RPi GPIO 헤더에서 UART TX (GPIO14, pin 8)와 UART RX (GPIO15, pin 10)를 점퍼선으로 직접 연결한다.
4. minicom 실행: `minicom -D /dev/ttyAMA0 -b 115200`
5. 키보드로 문자를 입력한다.

**예상 결과:**
- 입력한 문자가 그대로 화면에 출력된다 (TX로 보낸 데이터가 RX로 돌아와 표시).
- echo가 없으면 TX-RX 연결 불량, baud rate 불일치, 또는 UART 미활성화.

**검증 방법:**
- 다양한 문자(알파벳, 숫자, 특수문자)를 입력하여 모두 정확히 echo되는지 확인.
- loopback 점퍼를 빼면 echo가 즉시 중단되는지 확인 (TX-RX 연결이 실제로 동작하는 증거).

---

### 실습 2: PE204 부트 로그 캡처

**시나리오:** RPi UART를 PE204에 연결하고, PE204 전원을 인가하여 부트 로그를 실시간으로 캡처한다. 이 로그가 이후 모든 글리칭 실험의 기준 데이터가 된다.

**절차:**
1. **배선** (구성도 참조):
   - RPi TX (GPIO14) -> PE204 UART RX
   - RPi RX (GPIO15) -> PE204 UART TX
   - RPi GND -> PE204 GND (공통 GND 필수)
2. minicom을 캡처 모드로 실행:
   ```
   minicom -D /dev/ttyAMA0 -b 115200 --capturefile=pe204_boot.log
   ```
3. PE204에 전원을 인가한다 (USB 또는 DC 어댑터).
4. 부트 로그가 출력될 때까지 대기한다 (보통 수 초 이내).
5. Linux 커널이 완전히 부팅될 때까지 캡처를 유지한다.
6. `Ctrl-A Q`로 minicom 종료.

**예상 결과 -- PE204 부트 로그 발췌:**

```
U-Boot SPL 2013.07-svn2919 (Apr 27 2022 - 13:53:03)
Timer init
CLK stop
PLL init
pll_init:366
pll_init:380
sdram init start
sdram init ok
...

U-Boot 2013.07-svn2919 (Apr 27 2022 - 13:53:03)

Board: ISVP (Ingenic XBurst T31 SoC)
DRAM:  64 MB
...
Hit any key to stop autoboot:  0
...
Verifying Checksum ... OK
...
Starting kernel ...
...
Linux version 3.10.14 ...
```

**검증 방법:**
- 캡처 파일 `pe204_boot.log`에 "U-Boot SPL" 문자열이 포함되어 있다.
- "Hit any key to stop autoboot" 문자열이 존재한다.
- "Verifying Checksum" 문자열이 존재한다.
- "Starting kernel" 문자열이 존재한다.
- 출력이 깨진 문자(gibberish)가 아닌 읽을 수 있는 ASCII 텍스트다 (baud rate 일치 확인).

---

### 실습 3: 부트 타임라인 작성

**시나리오:** 실습 2에서 캡처한 부트 로그를 분석하여 각 부트 단계의 시간을 추출하고, ms 단위 타임라인을 작성한다. 이 타임라인이 Module 05(실전 글리칭)에서 offset 범위를 결정하는 기초 데이터가 된다.

**절차:**
1. 부트 로그에서 주요 이벤트를 식별한다:
   - `U-Boot SPL 2013.07` -- SPL 시작
   - `sdram init ok` -- DRAM 초기화 완료
   - `U-Boot 2013.07` -- U-Boot proper 시작
   - `Hit any key to stop autoboot:  0` -- autoboot 카운트다운 시작/완료
   - `Verifying Checksum ... OK` -- 커널 이미지 무결성 검증
   - `Starting kernel ...` -- 커널 핸드오프
   - `Linux version 3.10.14` -- 커널 시작
2. 각 이벤트 사이의 시간 간격을 측정한다. 방법:
   - **방법 A**: minicom 타임스탬프 기능 사용 (`Ctrl-A N` 또는 `--timestamp` 옵션)
   - **방법 B**: 오실로스코프 CH3 (UART TX)에서 파형 타이밍 측정
   - **방법 C**: RPi 측 Python 스크립트로 시리얼 읽기 + `time.time()` 기록
3. 타임라인 표를 작성한다:

| 이벤트 | 전원 인가 후 경과 시간 (ms) | 구간 소요 (ms) | 글리치 관련성 |
|--------|---------------------------|----------------|---------------|
| 전원 인가 | 0 | - | 기준점 |
| SPL 시작 | ?ms | ?ms | Boot ROM -> SPL 로드 시간 |
| DRAM 초기화 완료 | ?ms | ?ms | - |
| U-Boot proper 시작 | ?ms | ?ms | - |
| autoboot 카운트다운 | ?ms | ?ms | 글리치 윈도우 시작 후보 |
| **Checksum 검증** | **?ms** | **?ms** | **핵심 글리치 타깃** |
| Kernel 시작 | ?ms | ?ms | 글리치 윈도우 종료 |

**예상 결과:**
- 전원 인가부터 kernel 시작까지 수백 ms ~ 수 초.
- Checksum 검증 구간이 수 ms ~ 수십 ms 범위로 측정된다.
- 이 구간이 Module 05에서 `glitch_offset` 파라미터의 탐색 범위가 된다.

**검증 방법:**
- 타임라인의 모든 "?" 칸이 실측값으로 채워진다.
- 여러 번 부팅하여 시간 편차가 일관적인지 확인 (편차 < 5% 이면 타이밍이 결정론적).
- "Verifying Checksum" 이벤트의 절대 시간과 소요 시간을 기록한다.

---

### 실습 4: RPi GPIO 제어

**시나리오:** RPi.GPIO 또는 gpiod 라이브러리로 GPIO 핀을 프로그래밍 방식으로 제어한다. 구성도의 GPIO_POWER, GPIO_GLITCH 역할을 소프트웨어로 재현하는 준비 단계다.

**절차:**
1. RPi에 RPi.GPIO 설치 확인: `python3 -c "import RPi.GPIO; print(RPi.GPIO.VERSION)"`
2. 테스트용 GPIO 핀(예: GPIO18)에 LED + 330 ohm 저항을 연결한다.
3. 다음 Python 스크립트를 실행한다:

```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
GPIO.setup(18, GPIO.OUT)

# 1초 간격 토글
for i in range(10):
    GPIO.output(18, GPIO.HIGH)
    time.sleep(1)
    GPIO.output(18, GPIO.LOW)
    time.sleep(1)

GPIO.cleanup()
```

4. LED가 1초 간격으로 점멸하는지 확인한다.
5. 멀티미터로 HIGH 시 전압(3.3V), LOW 시 전압(0V)을 측정한다.
6. (추가) `time.sleep()` 값을 0.001 (1ms), 0.0001 (100us)로 줄여가며 최소 토글 속도를 측정한다. 오실로스코프가 있으면 실제 파형을 관측한다.

**예상 결과:**
- 1초 간격: LED가 정확히 점멸한다.
- HIGH 시 멀티미터: 약 3.3V.
- LOW 시 멀티미터: 약 0V.
- 토글 속도 한계: RPi.GPIO의 Python 제어는 약 수 us ~ 수십 us 수준의 최소 펄스 폭을 생성할 수 있다. C/직접 레지스터 접근 시 더 빠르다.

**검증 방법:**
- LED 점멸이 예상 주기와 일치한다.
- 멀티미터 측정값이 HIGH = 3.3V (+/- 0.1V), LOW = 0V (+/- 0.05V).
- 이 GPIO 제어 능력이 구성도의 GPIO_POWER(IRLZ44N Gate 구동)와 GPIO_GLITCH(IRLML6344 Gate 구동)의 기반이 된다.

---

## 5. 체크포인트

**Q1: PE204의 UART baud rate는 얼마인가?**

> A: **115200 baud**. 직렬 포트는 ttyS1이다. RPi 측에서는 /dev/ttyAMA0 (또는 /dev/serial0)를 115200 baud로 설정하여 연결한다. Baud rate가 일치하지 않으면 출력이 깨진 문자(gibberish)로 나타난다.

**Q2: U-Boot에서 kernel으로의 전환점을 부트 로그에서 어떻게 식별하는가?**

> A: **"Starting kernel ..."** 문자열이 출력되는 시점이 U-Boot에서 Linux kernel로의 제어권 이양(handoff) 시점이다. 이 직전에 "Verifying Checksum ... OK"가 출력되며, 이것은 U-Boot가 커널 이미지의 CRC/checksum을 검증한 결과다. 검증 통과 후 `bootm` 명령이 커널 엔트리 포인트로 점프한다. 이 전환 이후에는 U-Boot 코드가 더 이상 실행되지 않는다.

**Q3: 글리치 타이밍에 부트 시퀀스 이해가 필수인 이유는?**

> A: voltage glitch의 목표는 **특정 보안 검증 코드가 실행되는 정확한 시간 윈도우**에 전압 강하를 가하는 것이다. 예를 들어 U-Boot의 `Verifying Checksum` 단계에서 CRC 비교 결과를 저장하는 레지스터나 분기 조건을 교란하면, 변조된 커널 이미지도 "OK"로 통과시킬 수 있다. 부트 시퀀스를 모르면 (1) 어떤 시점에 글리치를 가해야 하는지 알 수 없고, (2) 글리치 결과가 성공인지 단순 크래시인지 구분할 수 없으며, (3) offset 파라미터의 탐색 범위를 합리적으로 설정할 수 없다. 타임라인(실습 3)이 offset 범위의 기초 데이터가 되는 이유가 여기에 있다.

**Q4: T31L은 ARM인가, MIPS인가?**

> A: **MIPS XBurst** 아키텍처다. 클럭 속도는 **1008MHz** (약 1GHz). Ingenic이 자체 설계한 XBurst 코어로, 표준 MIPS32 명령어 세트를 기반으로 하되 전력 효율을 위한 수정이 가해져 있다. ARM이 아니므로 ARM용 툴체인이나 디버거를 사용할 수 없다. MIPS용 cross-compiler (mips-linux-gnu-gcc 등)와 MIPS 디스어셈블러(Ghidra의 MIPS 모듈 등)가 필요하다. U-Boot 2013.07 소스에서 Ingenic T31 관련 보드 설정 파일을 찾으면 부트 과정의 세부 동작을 파악할 수 있다.

---

## 6. 예상 소요 시간

| 항목 | 시간 |
|------|------|
| 영상 시청 + 개념 학습 (UART, 부트 시퀀스, GPIO) | 4-5시간 |
| RPi UART 설정 + minicom/screen 환경 구축 | 2시간 |
| 실습 1 (UART Loopback) | 1시간 |
| 실습 2 (PE204 부트 로그 캡처) | 2-3시간 (배선 + 트러블슈팅 포함) |
| 실습 3 (부트 타임라인 작성) | 3-4시간 (여러 번 부팅 + 시간 측정) |
| 실습 4 (RPi GPIO 제어) | 2시간 |
| HHH Ch 3, Ch 5 읽기 (또는 무료 대안) | 3-4시간 |
| OpenIPC/T31 자료 조사 | 2시간 |
| **합계** | **19-23시간 (2-3주)** |

---

## 7. 스킵 조건

다음 조건을 **모두** 만족하면 이 모듈의 학습 파트를 건너뛸 수 있다:

- UART 프로토콜(start/stop bit, baud rate)을 설명할 수 있다.
- RPi에서 minicom 또는 screen으로 시리얼 통신을 설정한 경험이 있다.
- 임베디드 부트 시퀀스(ROM -> bootloader -> kernel)를 설명할 수 있다.
- GPIO를 프로그래밍 방식으로 제어한 경험이 있다.

**단, 스킵하더라도 실습 2(PE204 부트 로그 캡처)와 실습 3(부트 타임라인 작성)은 반드시 수행해야 한다.** 이 두 실습의 결과물(부트 로그 파일, 타임라인 표)이 이후 모듈의 입력 데이터로 사용된다.

스킵 가능 시: [Module 03: 하드웨어 보안 기초](03_hw_security.md)로 진행한다.

---

## 8. 다음 모듈

[Module 03: 하드웨어 보안 기초](03_hw_security.md) -- Fault injection 이론, voltage glitching 메커니즘, 공격 모델을 다룬다.
