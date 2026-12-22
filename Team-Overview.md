<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki)

# 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| **목적** | 같은 생산 조건에서 여러 스케줄링 방식의 전체 작업 완료 시각을 비교한다. |
| **대상** | 유연 잡숍 스케줄링(FJSP)을 기반으로 한 일반 생산 문제와 반도체 제조 공정 |
| **적용 범위** | 사전 구성한 배치, 공정별 설비 선택, 설비군 재방문, 셋업과 설비 보전 |
| **보류 범위** | 동적 배치 편성, 유한 버퍼, AGV·OHT 배차는 보류했다. 3D 재생은 제안 단계다. |
| **성공 기준** | 미정. 첫 비교 지표는 마지막 작업의 완료 시각인 makespan이며 목표 수치는 정해지지 않았다. |
| **미결 사항** | 벤치마크와 입력 형식, 정책이 볼 수 있는 정보, Q-Time 위반 처리, 엔진과 알고리즘 선정 |

## 1. 목적

| 방식 | 배정 시점 | 시뮬레이터의 역할 |
| --- | --- | --- |
| 사전 스케줄 평가 | 실행 전 | 미리 정한 일정에 따라 공정을 진행하고 결과를 기록한다. |
| 동적 의사결정 | 실행 중 | 현재 상태를 정책에 전달하고 정책이 선택한 행동을 실행한다. |

## 2. 적용 범위

대기 중인 작업 두 개가 같은 설비를 사용할 수 있다고 하자. 하나를 먼저 배정하면 다른 하나는 기다리거나 허용된 다른 설비로 가야 한다. 이 선택은 두 작업의 다음 공정 시작 시각과 전체 일정에 영향을 준다.

초기 모델에서는 배치 하나를 Job 하나로 보고, 공용 버퍼의 용량은 무한대로 두며 공정 사이의 이동 시간은 0으로 둔다.

## 3. 보류 범위

**3D 재생 제안**은 실행 이력을 통해 특정 시점의 작업과 설비 상태를 복원하는 기능이다. 화면에 이동 장면을 그리더라도 초기 모델에서 운반 시간은 0으로 유지한다.

## 항목별 근거

| 항목 | 관련 지식 및 상태 |
| --- | --- |
| 목적 | [K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향 · [K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준 |
| 대상 | [K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 |
| 적용 범위 | [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 |
| 보류 범위 | [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 · [K-011](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-011.json) 기능 제안 |
| 성공 기준 | [K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준 · [K-010](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-010.json) 선정 보류 |
| 미결 사항 | [K-002](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-002.json) 선정 보류 · [K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향 · [K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) 미결 질문 · [K-010](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-010.json) 선정 보류 |

### 원자료

- [S-001 · 범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)
- [S-002 · 기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)
- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
