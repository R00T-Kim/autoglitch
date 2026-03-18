# configs/

캠페인 실행에 필요한 모든 설정 파일 — 기본값, 타깃 프로파일, 하드웨어 프로파일, 안전 정책.

| 파일 / 디렉토리 | 설명 |
|-----------------|------|
| `default.yaml` | 전역 기본값 (`config_version: 3` 필수). 타깃/하드웨어 미지정 시 폴백. |
| `targets/stm32f3.yaml` | STM32F3 타깃 프로파일 (전압 범위, 클럭 오프셋, 타이밍 파라미터) |
| `targets/nrf52.yaml` | nRF52 타깃 프로파일 |
| `targets/esp32.yaml` | ESP32 타깃 프로파일 |
| `hardware_profiles/mock-hardware.yaml` | 가상 하드웨어 — 실장비 없이 로컬 개발/테스트용 |
| `hardware_profiles/serial-json-hardware.yaml` | `autoglitch.v1` JSONL typed serial 백엔드 (공식 권장 경로) |
| `hardware_profiles/serial-command-hardware.yaml` | legacy text serial 백엔드 (호환성 확인용) |
| `hardware_profiles/chipwhisperer-hardware.yaml` | ChipWhisperer USB 백엔드 |
| `policy/default_policy.yaml` | 안전 제약, 워치독, 복구 정책 기본값 |
| `local/hardware.yaml` | **gitignore됨** — 머신별 실장비 바인딩 (포트, 시리얼 번호 등) |

`configs/local/`은 커밋되지 않는 머신별 상태 디렉토리다. 어댑터 해석 순서: CLI 명시 override → `configs/local/hardware.yaml` → 자동 감지 → mock fallback.
