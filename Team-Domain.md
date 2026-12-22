<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki)

# 도메인 지식 · 생산 스케줄링

| 항목 | 내용 |
| --- | --- |
| **적용 대상** | 설비별로 수행할 수 있는 공정이 정해진 생산 일정 |
| **핵심 용어** | Job은 작업 단위, Operation은 공정 하나, Machine은 그 공정을 수행할 설비 한 대다. |
| **관계** | 한 Job은 여러 공정을 순서대로 거친다. 각 공정은 허용된 설비 중 한 대에 배정한다. |
| **적용 조건** | 초기 모델에서 설비 한 대는 한 번에 한 Job만 처리한다. 대기 공간은 공용 무한 버퍼다. |
| **예시** | 가공 → 검사 → 가공 경로에서 같은 설비군을 두 번 방문하는 경우 |
| **한계** | 대기 공간에 여유가 있어도 공정 간 허용 시간(Q-Time)을 넘길 수 있다. |

## 1. 핵심 용어

가공 → 검사 → 가공 순서로 이동하는 제품 묶음을 예로 들면 다음과 같다.

| 용어 | 예시에서 가리키는 대상 | 일정에 기록할 내용 |
| --- | --- | --- |
| Job · 작업 | 공장에 들어온 제품 묶음 하나 | 거쳐야 할 공정 순서 |
| Operation · 공정 | 첫 가공, 검사, 두 번째 가공 각각 | 앞 공정의 완료 여부와 사용 가능한 설비 |
| Machine · 설비 | 실제로 한 공정을 수행하는 장비 한 대 | 언제 어떤 작업을 처리하는지 |

## 2. 예시

| 구분 | 예시 | 표현 방법 | 설계 상태 |
| --- | --- | --- | --- |
| 재진입 | 검사 후 예정된 두 번째 가공을 위해 같은 설비군에 다시 간다. | 공정 순번으로 두 방문을 구분한다. | 초기 범위 |
| 재가공 | 검사 결과에 따라 앞 공정을 다시 수행한다. | 분기와 반복 종료 조건이 필요하다. | 확장 후보 |

## 3. 한계

첫 가공이 끝나는 순간부터 검사가 시작되는 순간까지를 한 구간으로 볼 수 있다. 이 구간에 허용된 최대 시간이 있다면 검사를 기다린 시간이 그 한도를 넘었는지 확인한다. 이때의 공정 간 시간 제약이 Q-Time이다.

대기 공간이 충분해도 시간이 지나면 위반이 생길 수 있다. 위반 이후의 처리 방법은 [일정 평가와 Q-Time](Team-Design-evaluation)에서 다룬다.

## 항목별 근거

| 항목 | 관련 지식 및 상태 |
| --- | --- |
| 적용 대상 | [K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 |
| 핵심 용어 | [K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 |
| 관계 | [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 |
| 적용 조건 | [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 |
| 예시 | [K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-006](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-006.json) 확장 후보 |
| 한계 | [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) 미결 질문 |

### 원자료

- [S-001 · 범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)
- [S-002 · 기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)
- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
