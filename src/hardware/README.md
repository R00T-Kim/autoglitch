# src/hardware/

하드웨어 추상화 레이어 — 어댑터/프로파일/바인딩 프레임워크를 통해 글리처 백엔드를 교체 가능하게 만든다.

어댑터 해석 순서: CLI override → `configs/local/hardware.yaml` → 자동 감지 → mock fallback.

## Public API

| 파일 | 설명 |
|------|------|
| `framework.py` | 외부에서 사용하는 유일한 진입점 — 프로파일 로드, 어댑터 해석, 바인딩 관리 |
| `base.py` | 모든 어댑터가 구현해야 하는 `HardwareAdapter` 인터페이스 |

## Framework Internals

| 파일 | 설명 |
|------|------|
| `_framework_models.py` | `Profile`, `Binding`, `Registry` 데이터클래스 정의 |
| `_framework_adapters.py` | 프로파일 YAML 로딩, 레지스트리 구성 |
| `_framework_resolution.py` | 포트 스캔 및 어댑터 자동 해석 로직 |
| `_framework_capabilities.py` | 필수 capability 필터링 (글리처가 특정 기능을 지원하는지 검증) |
| `_framework_locks.py` | 바인딩 단위 런타임 락 (동일 장비 중복 접근 방지) |
| `_framework_doctor.py` | 온보딩 진단 — 연결 문제 자가 점검 및 안내 |

## Adapters

| 파일 | 설명 |
|------|------|
| `mock.py` | 가상 글리처 — 실장비 없이 단위 테스트 및 로컬 개발용 |
| `typed_serial_hardware.py` | `autoglitch.v1` JSONL typed serial 백엔드 (공식 권장 경로) |
| `serial_hardware.py` | legacy text serial 백엔드 (호환성 확인용) |
| `serial_async_hardware.py` | asyncio 기반 serial 백엔드 |
| `chipwhisperer_hardware.py` | ChipWhisperer USB 백엔드 |
