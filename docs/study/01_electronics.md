# Module 01: 전기/전자 기초

> 예상 소요: 1-2주

---

## 1. 학습 목표

이 모듈을 완료하면 다음을 할 수 있어야 한다:

1. 옴의 법칙(V=IR)으로 글리칭 회로의 전류/전압을 계산할 수 있다.
2. MOSFET N-ch의 Gate/Drain/Source 역할을 설명하고, IRLML6344 및 IRLZ44N 데이터시트에서 핵심 파라미터(Vgs(th), Rds(on), Id(max))를 읽을 수 있다.
3. 멀티미터로 저항, 전압, 도통을 측정할 수 있다.
4. 브레드보드에서 LED + 저항 + MOSFET 스위칭 회로를 만들 수 있다.
5. `docs/hardware_setup_diagram.svg`의 모든 연결을 전기적으로 설명할 수 있다.

---

## 2. 핵심 개념 테이블

| 개념 | 설명 | PE204 공략 관련성 |
|------|------|-------------------|
| **전압/전류/저항 (V=IR)** | 옴의 법칙. 회로의 전압(V), 전류(I), 저항(R) 사이의 기본 관계. 직렬 회로에서 전압은 분배되고, 전류는 동일하다. | PE204의 T31L SoC는 VCC 3.3V로 동작한다. 크라우바 글리치 시 VCC_T31 레일이 GND로 순간 단락되면서 전압 강하가 발생한다. 이때 강하 크기와 지속 시간을 예측하려면 V=IR 계산이 필수다. PSU 3.3V 출력에서 IRLZ44N Rds(on) 양단의 전압 강하도 이 법칙으로 계산한다. |
| **MOSFET (N-ch)** | N-channel MOSFET은 Gate 전압이 threshold(Vgs(th)) 이상이면 Drain-Source 간 도통된다. 전압 제어 스위치로 동작하며, BJT와 달리 Gate에 전류가 거의 흐르지 않는다. | PE204 셋업에서 MOSFET 2개가 각각 다른 역할을 한다. **IRLZ44N**(TO-220 패키지)은 전원 스위치로서 PSU 3.3V와 VCC_T31 레일 사이에 위치하여 타깃 전원을 on/off한다. **IRLML6344**(SOT-23 패키지)는 크라우바로서 VCC_T31 레일과 GND 사이에 위치하여, Gate에 펄스가 들어오면 전원 레일을 순간 단락시켜 글리치를 유발한다. |
| **Pull-up/Pull-down 저항** | GPIO 핀이 floating(미연결) 상태일 때 전압이 불확정이 된다. Pull-down 저항(GND 연결)은 기본 LOW, pull-up 저항(VCC 연결)은 기본 HIGH 상태를 보장한다. | 구성도에서 IRLZ44N과 IRLML6344 모두 Gate에 **10k ohm pull-down 저항**이 연결되어 있다. Raspberry Pi가 꺼지거나 GPIO가 미설정 상태일 때 Gate가 floating되면 MOSFET이 의도치 않게 ON될 수 있다. Pull-down이 Gate를 확실히 LOW로 유지하여 안전을 보장한다. 또한 Gate 직렬 **1k ohm 저항**은 Pi GPIO를 Gate 충방전 돌입전류로부터 보호하고 스위칭 속도를 제어한다. |
| **디커플링 커패시터** | IC 전원 핀 근처에 배치하는 소용량 커패시터(보통 100nF, 10uF). 순간적인 전류 수요를 로컬에서 공급하고, 전원 노이즈를 필터링한다. | PE204 PCB의 T31L SoC 전원 핀 근처에는 디커플링 캡이 실장되어 있다. 이 캡이 글리치 에너지를 흡수하여 전압 강하를 완화한다. 효과적인 글리칭을 위해서는 이 캡의 위치를 파악하고, 경우에 따라 제거하거나 우회 경로(VCC_T31 레일 직접 접속)를 확보해야 한다. SoC 코어 전원과 I/O 전원의 디커플링 구조가 다를 수 있으므로 PCB 분석이 선행되어야 한다. |
| **공통 GND** | 회로에서 모든 장치가 동일한 기준 전위(0V)를 공유해야 한다. GND가 분리되면 전압 측정이 무의미하고 신호 통신이 불가능하다. | 구성도의 GND 버스가 이를 명확히 보여준다. **PSU GND, RPi GND, IRLML6344 Source(크라우바 GND), PE204 Target GND, Oscilloscope GND** 모두 하나의 공통 GND 버스로 연결된다. GND가 분리되면 UART 통신 오류, 글리치 파형 왜곡, 오실로스코프 측정 오류가 발생한다. 특히 PE204와 RPi 사이의 UART(115200 baud)는 공통 GND 없이 동작하지 않는다. |

---

## 3. 필수 자료

### 영상

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] All About Electronics YouTube "MOSFET Explained" (14min) | 영상 | N-ch MOSFET 동작 원리, Vgs(th) 개념, enhancement mode 설명. 이 영상 하나로 MOSFET 기초를 잡을 수 있다. |
| [무료] Ben Eater "Digital Electronics" 1-5편 | 영상 시리즈 | 브레드보드 사용법, 전원 공급, LED 회로 구성. 실습 1-2의 기반이 된다. |
| [무료] EEVblog #831 "Multimeter Basics" (16min) | 영상 | 멀티미터 DC 전압/저항/도통 측정 방법. 실습 전 반드시 시청. |

### 문서/튜토리얼

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [무료] SparkFun MOSFET 튜토리얼 (learn.sparkfun.com) | 웹 가이드 | MOSFET 심볼 읽기, N-ch vs P-ch, 실제 회로 적용 예시. |
| [무료] IRLML6344 데이터시트 (Infineon) | PDF | Vgs(th) 0.8V typ, Rds(on) 29m ohm (Vgs=2.5V), Id 5A max. SOT-23 패키지. 크라우바 MOSFET으로 사용하는 이유: 낮은 Vgs(th)로 3.3V GPIO에서 직접 구동 가능, 낮은 Rds(on)으로 효율적 단락. |
| [무료] IRLZ44N 데이터시트 (Infineon/IR) | PDF | Logic-level gate MOSFET. Vgs(th) 1-2V, Rds(on) 22m ohm (Vgs=5V). TO-220 패키지로 방열 용이. 전원 스위치로 사용하는 이유: 높은 Id(max) 47A, 안정적인 DC 전원 경로 제공. |

### 서적

| 자료 | 유형 | 핵심 내용 |
|------|------|-----------|
| [유료] The Hardware Hacking Handbook, Ch 2 "Electrical Engineering Basics" (pp.15-42) | 서적 | 하드웨어 해킹 관점의 전자 기초. 전압/전류/저항, 기본 부품, 측정 장비 사용법. |
| [무료 대안] SparkFun "What is Electricity?" + "Resistors" + "How to Use a Multimeter" 가이드 (learn.sparkfun.com) | 웹 가이드 | HHH Ch 2의 무료 대체. 개념 범위가 유사하다. |

---

## 4. 실습 과제

### 실습 1: LED 스위칭 회로

**시나리오:** 브레드보드에 3.3V 전원, 330 ohm 저항, LED를 직렬로 연결한다. RPi 3.3V 핀 또는 외부 3.3V PSU를 전원으로 사용한다.

**절차:**
1. 3.3V(+) → 330 ohm 저항 → LED anode → LED cathode → GND 순서로 연결한다.
2. 멀티미터를 DC 전압 모드로 설정하고 LED 양단 전압(V_LED)을 측정한다.
3. 저항 양단 전압(V_R)을 측정한다.
4. V_LED + V_R을 계산하여 V_supply와 비교한다.

**예상 결과:**
- LED가 점등된다.
- V_LED는 약 1.8-2.2V (적색 LED 기준).
- V_R은 약 1.1-1.5V.
- V_LED + V_R = V_supply (3.3V), 오차 5% 이내.

**검증 방법:**
- 키르히호프의 전압 법칙(KVL) 확인: V_LED + V_R = V_supply 성립 여부.
- 옴의 법칙으로 전류 계산: I = V_R / 330. 결과가 ~3-5mA 범위인지 확인.

---

### 실습 2: MOSFET 스위칭

**시나리오:** IRLZ44N MOSFET을 브레드보드에 배치하고, Gate를 RPi GPIO(3.3V)로 제어하여 Drain-Source 간 LED 부하를 on/off한다. 구성도의 전원 스위치 역할을 소규모로 재현한다.

**절차:**
1. IRLZ44N 핀 배치 확인: Gate(좌), Drain(중), Source(우) (데이터시트 참조, 패키지 방향 주의).
2. Drain ← 3.3V(+), Source → 330 ohm → LED → GND.
3. Gate ← RPi GPIO 핀 (1k ohm 직렬 저항 포함).
4. Gate ↓ 10k ohm pull-down → GND.
5. GPIO를 HIGH(3.3V)로 설정 → LED 점등 확인.
6. GPIO를 LOW(0V)로 설정 → LED 소등 확인.
7. 멀티미터로 ON 상태의 Drain-Source 전압(Vds) 측정.

**예상 결과:**
- GPIO HIGH: LED 점등, Vds 약 0V (수십 mV 이하, Rds(on) * I).
- GPIO LOW: LED 소등, Vds 약 Vdd (3.3V).

**검증 방법:**
- ON 시 Vds < 50mV이면 MOSFET이 포화 영역에서 완전히 도통된 것이다.
- OFF 시 Vds = Vdd이면 MOSFET이 완전 차단된 것이다.
- 이것이 구성도에서 IRLZ44N이 PSU 3.3V → VCC_T31 경로를 스위칭하는 원리와 동일하다.

---

### 실습 3: Pull-down 저항 효과 확인

**시나리오:** 실습 2의 회로에서 10k ohm pull-down 저항의 유무에 따른 동작 차이를 관찰한다. 구성도에서 두 MOSFET 모두에 10k pull-down이 있는 이유를 체험한다.

**절차:**
1. 실습 2 회로에서 pull-down 저항을 **제거**한다.
2. RPi GPIO를 input 모드(high-impedance)로 설정하거나 점퍼를 빼서 Gate를 floating 상태로 만든다.
3. LED 상태를 관찰한다. 여러 번 반복하여 일관성을 확인한다.
4. 10k pull-down 저항을 **다시 연결**한다.
5. 동일하게 Gate를 floating 상태로 만들고 LED 상태를 관찰한다.

**예상 결과:**
- Pull-down 없음 + Gate floating: LED가 불안정하게 점멸하거나, 예측 불가능하게 켜져 있을 수 있다. Gate가 주변 정전기/노이즈를 픽업한다.
- Pull-down 있음 + Gate floating: LED가 확실히 OFF. 10k 저항이 Gate를 GND로 끌어내려 0V를 유지한다.

**검증 방법:**
- Pull-down 없을 때 멀티미터로 Gate 전압 측정: 불안정한 값 (0.5-2V 사이에서 변동).
- Pull-down 있을 때 Gate 전압 측정: 안정적으로 0V 근처.
- 결론: PE204 셋업에서 RPi가 재부팅되거나 GPIO 초기화 전에 Gate가 floating되면, pull-down 없이는 의도치 않은 글리치가 발생할 수 있다.

---

### 실습 4: 구성도 분석 (hardware_setup_diagram.svg)

**시나리오:** `docs/hardware_setup_diagram.svg`를 열어 모든 연결의 전기적 역할을 분석하고, 문서로 정리한다.

**절차:**
1. SVG 파일을 브라우저에서 열어 전체 구성을 파악한다.
2. 아래 표를 채운다 (직접 작성):

| 연결 경로 | 출발 | 도착 | 전기적 역할 | 신호 유형 |
|-----------|------|------|-------------|-----------|
| PSU V+ → IRLZ44N Drain | KORAD KA3005D (+) | IRLZ44N Drain | 3.3V DC 전원 공급 | 전원 |
| IRLZ44N Source → VCC_T31 | IRLZ44N Source | VCC_T31 레일 | 스위칭된 전원 출력 | 전원 |
| VCC_T31 → PE204 VCC | VCC_T31 레일 | T31L SoC | 타깃 전원 | 전원 |
| IRLML6344 Drain ← VCC_T31 | VCC_T31 레일 | IRLML6344 Drain | 글리치 단락 경로 (입력) | 글리치 |
| IRLML6344 Source → GND | IRLML6344 Source | 공통 GND | 글리치 단락 경로 (출력) | 글리치 |
| RPi GPIO_POWER → IRLZ44N Gate | RPi GPIO | IRLZ44N Gate (1k ohm 경유) | 전원 on/off 제어 | 디지털 제어 |
| RPi GPIO_GLITCH → IRLML6344 Gate | RPi GPIO | IRLML6344 Gate (1k ohm 경유) | 크라우바 트리거 | 디지털 제어 |
| RPi UART TX/RX → PE204 UART | RPi /dev/ttyAMA0 | PE204 ttyS1 | 부트 로그 수집, 115200 baud | 데이터 |
| Host PC → RPi | USB/SSH | RPi | autoglitch CLI 원격 제어 | 제어 |
| 공통 GND 버스 | 전체 | 전체 | 기준 전위 공유 | GND |
| Scope CH1 → VCC_T31 | Rigol DS1054Z | VCC_T31 레일 | 글리치 파형 관측 | 관측 |
| Scope CH2 → GPIO_GLITCH | Rigol DS1054Z | RPi GPIO | 트리거 타이밍 관측 | 관측 |
| Scope CH3 → UART TX | Rigol DS1054Z | UART 라인 | 부트 로그 파형 관측 | 관측 |

3. 글리치 동작 원리를 한 문장으로 서술한다: "GPIO_GLITCH가 HIGH가 되면 IRLML6344가 도통되어 VCC_T31이 GND로 순간 단락, T31L CPU 전압이 강하하여 비트 플립이 유도된다."

**예상 결과:**
- 표의 모든 칸이 채워진다.
- 전원 경로(적색), 신호 경로(청색), GND 경로(녹색), 글리치 경로(주황), 관측 경로(점선)의 구분이 명확하다.

**검증 방법:**
- 연결 12개 모두의 역할을 설명할 수 있다.
- "이 선을 빼면 무슨 일이 발생하는가?"에 대해 각각 답할 수 있다.
- 예: "PSU GND를 공통 버스에서 분리하면?" → "전체 회로의 기준 전위가 사라져 UART 통신 불가, 글리치 경로 단절, 오실로스코프 측정 무의미."

---

## 5. 체크포인트

**Q1: IRLML6344 Gate에 3.3V를 인가하면 어떤 일이 발생하는가?**

> A: IRLML6344의 Vgs(th)는 0.8V이므로, 3.3V Gate 전압은 threshold를 크게 초과한다. MOSFET이 완전히 도통(ON)되어 Drain-Source 간 저항이 Rds(on) = 29m ohm 수준으로 떨어진다. Drain이 VCC_T31 레일에, Source가 GND에 연결되어 있으므로, VCC_T31이 사실상 GND로 단락된다. T31L SoC의 전원 전압이 급격히 강하하여 CPU 내부에서 비트 플립이 유도된다. 이것이 voltage glitch의 핵심 메커니즘이다.

**Q2: 크라우바 MOSFET의 Gate에 1k ohm 직렬 저항이 필요한 이유는?**

> A: 두 가지 목적이 있다. (1) **GPIO 보호**: MOSFET Gate는 커패시턴스를 가진다. Gate를 충전/방전할 때 순간 돌입전류가 발생하는데, 1k ohm 저항이 이 전류를 제한하여 RPi GPIO 핀(최대 16mA)을 보호한다. (2) **스위칭 속도 제어**: Gate 저항과 Gate 커패시턴스가 RC 시정수를 형성한다. 저항값을 조정하면 MOSFET의 turn-on/turn-off 속도를 제어할 수 있다. 글리치 폭(width)을 정밀하게 조절하는 데 영향을 준다. 저항이 너무 크면 스위칭이 느려지고, 너무 작으면 GPIO에 과전류가 흐른다.

**Q3: Pull-down 10k ohm이 없는 상태에서 RPi가 꺼지면 어떤 일이 발생하는가?**

> A: RPi가 꺼지면 GPIO 핀이 high-impedance(고임피던스) 상태가 된다. Pull-down 저항이 없으면 MOSFET Gate가 floating 상태가 되어 주변 정전기, 전자파 노이즈 등에 의해 전압이 불확정적으로 변한다. IRLML6344의 Vgs(th)가 0.8V로 매우 낮기 때문에, 미약한 노이즈만으로도 Gate 전압이 threshold를 넘어 MOSFET이 의도치 않게 ON될 수 있다. 결과적으로 VCC_T31이 GND로 단락되어 PE204에 비정상적인 글리치가 반복 발생하거나, 전원이 불안정해져 타깃 보드가 손상될 수 있다. 10k pull-down은 Gate를 확실히 0V로 유지하여 이를 방지한다.

---

## 6. 예상 소요 시간

| 항목 | 시간 |
|------|------|
| 영상 시청 + 개념 학습 | 3-4시간 |
| 데이터시트 읽기 (IRLML6344, IRLZ44N) | 2시간 |
| 실습 1 (LED 회로) | 1시간 |
| 실습 2 (MOSFET 스위칭) | 2시간 |
| 실습 3 (Pull-down 효과) | 1시간 |
| 실습 4 (구성도 분석) | 2-3시간 |
| **합계** | **11-13시간 (1-2주)** |

---

## 7. 스킵 조건

다음 조건을 **모두** 만족하면 이 모듈을 건너뛸 수 있다:

- MOSFET N-ch의 Gate threshold 개념을 알고 있다.
- 멀티미터로 전압/저항/도통 측정 경험이 있다.
- 옴의 법칙으로 간단한 회로 계산을 할 수 있다.
- 브레드보드 사용 경험이 있다.

**스킵 시 확인 사항:** "IRLML6344의 Vgs(th)가 0.8V이고, 3.3V GPIO로 직접 구동 가능하며, Gate 직렬 1k ohm은 GPIO 보호와 스위칭 속도 제어 목적이다"를 설명할 수 있는가? 가능하면 [Module 02: 디지털 회로, MCU, 부트 프로세스](02_digital_mcu.md)로 진행한다.

---

## 8. 다음 모듈

[Module 02: 디지털 회로, MCU, 부트 프로세스](02_digital_mcu.md) -- UART 통신, PE204 부트 시퀀스 분석, RPi GPIO 제어를 다룬다.
