# docs/

AUTOGLITCH 프로젝트의 설계 문서, 운영 가이드, 연구 맥락을 모아 둔 디렉토리.

| 파일 | 설명 |
|------|------|
| `ARCHITECTURE.md` | 전체 시스템 아키텍처 — 파이프라인 구조, 레이어 역할, 최신 소프트웨어 변경 이력 |
| `RUNBOOK.md` | 실험 실행 절차 — 품질 게이트, CLI 사용법, 결과 해석 |
| `REAL_HARDWARE_CHECKLIST.md` | 실장비 연결 후 첫 실행부터 RC 검증까지의 단계별 체크리스트 |
| `HARDWARE_BOM.md` | 실사용 하드웨어 BOM (글리처, 타깃 보드, 전원/계측 장비) |
| `SAFETY.md` | 전압/전류 안전 제약, 워치독 정책, 복구 절차 |
| `PLUGIN_SDK.md` | Observer/Classifier/Mapper 플러그인 manifest v1 작성 및 등록 방법 |
| `CHIPWHISPERER_ADAPTER_PLAN.md` | ChipWhisperer USB 백엔드 어댑터 구현 계획 및 현재 상태 |
| `ARTIFACT_BUNDLE_SCHEMA.md` | 캠페인 결과 아티팩트 번들 스키마 v1 정의 |
| `BENCHMARK_SCHEMA.md` | backend × algorithm 비교 벤치마크 스키마 및 CLI 사용법 |
| `ROADMAP.md` | 연구 로드맵 — 단계별 목표와 우선순위 |
| `RESEARCH_POSITIONING.md` | 기존 fault injection 도구 대비 차별점 및 연구 포지셔닝 메모 |
| `RELATED_RESEARCH.md` | 관련 선행연구, 오픈소스 도구, 참고 논문 목록 |
| `SOFTWARE_EVOLUTION_2026.md` | 외부 레퍼런스 기반 소프트웨어 개선 항목 우선순위 및 적용 현황 |
| `HIL_VALIDATION_REPORT_2026Q1.md` | 2026 Q1 HIL(Hardware-in-the-Loop) 검증 보고서 템플릿 — 실측 데이터 대기 중 |
| `PLAN_IMPLEMENTATION_STATUS.md` | 구현 계획 대비 현재 완료 상태 스냅샷 |
| `hardware_setup_diagram.svg` | 하드웨어 연결 구성도 |
| [`study/`](study/README.md) | Voltage Glitching 학습 로드맵 (전자 기초 → PE204 공략, 6개 모듈) |

## 읽는 순서

**신규 기여자 (코드 파악 목적)**
1. `ARCHITECTURE.md` — 전체 구조 이해
2. `PLUGIN_SDK.md` — 확장 포인트 파악
3. `PLAN_IMPLEMENTATION_STATUS.md` — 현재 구현 범위 확인

**하드웨어 셋업 (실장비 연결)**
1. `HARDWARE_BOM.md` — 필요 장비 확인
2. `hardware_setup_diagram.svg` — 연결 구성 확인
3. `REAL_HARDWARE_CHECKLIST.md` — 단계별 실행
4. `SAFETY.md` — 안전 제약 숙지
5. `RUNBOOK.md` — 실험 운영

**연구 맥락 파악**
1. `RESEARCH_POSITIONING.md` — 차별점 이해
2. `RELATED_RESEARCH.md` — 선행연구 참고
3. `ROADMAP.md` — 향후 방향 확인
