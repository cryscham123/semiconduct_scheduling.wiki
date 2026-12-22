Welcome to the semiconduct_scheduling wiki!


<!-- team-wiki:start -->
## 반도체 공정 스케줄링

[3D 지식 그래프](https://cryscham123.github.io/semiconduct_scheduling/) · [저장소](https://github.com/cryscham123/semiconduct_scheduling) · [목표](https://github.com/cryscham123/semiconduct_scheduling/milestones) · [업무](https://github.com/cryscham123/semiconduct_scheduling/issues) · [변경 제안](https://github.com/cryscham123/semiconduct_scheduling/pulls)

### 프로젝트 지식

#### 범용 생산 스케줄링과 반도체 적용

유연 잡숍 스케줄링(FJSP)을 기반으로 여러 생산 환경에서 스케줄을 비교하는 시뮬레이터를 설계한다. 작업(Job), 공정(Operation), 설비(Machine)를 공통 용어로 쓰고 반도체 제조를 주요 적용 사례로 둔다. 아래 항목은 초기 설계와 미결 질문을 정리한 것이다.

[K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) · 2026-12-23 · [범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md) · [기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)

#### 공개 벤치마크와 데이터 형식

기존 프로젝트는 SMT2020을 작업 60개와 설비 60대로 재구성했다. 새 프로젝트에서는 일반 JSP·FJSP와 반도체용 SMT2020을 후보로 두고 원본 데이터, 실행 조건, 비교 지표를 함께 검토한다. 동적 배치 등 원본의 조건을 생략한다면 변경점을 밝히고 결과를 구분한다. 데이터셋과 입력 형식은 아직 정하지 않았다.

[K-002](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-002.json) · 2026-12-23 · [범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md) · [기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md) · [기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)

#### 작업 단위와 설비 배정

각 Job은 정해진 공정 순서를 따르며 같은 설비군을 다시 방문할 수 있다. 각 공정은 허용된 설비 중 한 대에서 수행한다. 배치는 투입 전에 구성해 Job 하나로 취급한다. 설비 한 대는 한 번에 한 Job만 처리하며, 엔진에서 배치를 모으거나 편성하는 결정은 다루지 않는다.

[K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) · 2026-12-23 · [기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)

#### 셋업·보전과 공정 간 이동

셋업 시간은 이전 작업과 다음 작업의 유형에 따라 정한다. 고장·수리와 예방보전은 기존 Weibull 고장 모델과 임계값·MTTF 기반 보전 방식을 출발점으로 둔다. 공용 무한 버퍼를 사용하고 이동 시간은 0으로 둔다. 유한 버퍼, AGV와 OHT 배차는 보류한다. 도착·가공·셋업·수리 시간의 변동을 적용할 범위는 실험별로 검토한다.

[K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) · 2026-12-23 · [기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md) · [기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)

#### 공정 전이와 경로 표현

순차 경로에서 같은 설비군을 다시 방문하는 경우는 공정 목록으로 표현할 수 있다. 선행 공정과 후속 공정을 잇는 전이(Transition)에 최소·최대 시간 간격을 두는 방향을 검토한다. 선행 공정의 완료부터 후속 공정의 시작까지 허용하는 간격을 정의하면 특정 공정 쌍에만 시간 제한을 둘 수 있다.

[K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) · 2026-12-23 · [공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)

#### 공정 그래프와 확률적 분기의 도입 조건

경로를 그래프로 관리할지는 대상 문제에 어떤 분기와 합류가 필요한지 보고 결정한다. 여러 선행 공정의 완료를 기다리는 경우, 정책이 경로를 선택하는 경우, 검사 결과로 경로가 갈리는 경우를 구분한다. 확률적 분기와 재가공은 후보로 남긴다. 재가공을 허용한다면 반복 종료 조건과 재방문 시 Q-Time을 다시 계산하는 규칙도 필요하다.

[K-006](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-006.json) · 2026-12-23 · [공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)

#### 사전 스케줄 평가와 동적 의사결정

사전에 만든 스케줄을 실행해 평가하는 방식과, 실행 중 관측한 상태로 다음 행동을 정하는 방식을 모두 지원하는 방향이다. 엔진은 실행 가능한 행동과 상태 변화를 관리하고 정책은 그중 하나를 선택한다. 기존의 즉시 배정 방식에 더해 의도적인 대기를 허용할 조건과 정책이 볼 수 있는 미래 정보의 범위는 정해야 한다.

[K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) · 2026-12-23 · [범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md) · [기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)

#### 기본 목적함수와 평가 지표

작업 수가 정해진 문제에서는 마지막 Job의 완료 시각인 makespan을 최소화하는 단일 목적함수로 시작한다. 엔진이 기록한 결과와 해의 점수를 계산하는 함수를 분리해 평가 기준을 교체할 수 있게 한다. 납기 지연이나 Q-Time 위반을 측정하더라도 기본 점수에 자동으로 더하지 않는다.

[K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) · 2026-12-23 · [공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md) · [기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)

#### Q-Time을 위반한 작업과 점수를 어떻게 처리할까?

공정 간 허용 시간(Q-Time)을 넘겼을 때 두 가지 쟁점이 남아 있다. 첫째, 해당 작업을 계속 진행할지, 재가공할지, 폐기할지 정해야 한다. 둘째, 위반한 스케줄을 허용할지, 허용한다면 초과 시간을 목적함수에 반영할지 정해야 한다. 초기에는 작업을 계속 진행하면서 위반 횟수와 초과 시간만 기록하자는 제안이 있다. 두 쟁점 모두 미결이다.

[K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) · 2026-12-23 · [공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md) · [기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)

#### 엔진과 스케줄링 알고리즘 선택

SimPy를 계속 사용할지와 정책을 어떻게 개선할지는 별도로 판단한다. 비교 후보는 디스패칭 규칙, 수리최적화·휴리스틱, 강화학습이다. 같은 입력과 관측 조건에서 해의 품질과 계산 시간을 비교하고, 강화학습을 검토할 때는 의사결정 지점까지 진행하는 속도도 측정하는 방안을 고려한다.

[K-010](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-010.json) · 2026-12-23 · [범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)

#### 이벤트 로그로 생산 과정 3D 재생

실행 이력을 이용해 특정 시점의 작업과 설비 상태를 복원하고 대기·셋업·가공·고장·수리 과정을 3D로 재생하는 기능을 구상한다. 공정 재방문을 구별할 수 있는 이벤트 식별 방식과 설비 배치 정보가 필요하다. 이동 시간이 0인 초기 모델에서 화면상 이동 연출은 운반 시간이나 차량 운행 실적으로 집계하지 않는다.

[K-011](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-011.json) · 2026-12-23 · [범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md) · [기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)

### 채택한 결정

- [PR-3/model](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 일반 생산 문제와 반도체 사례를 함께 다루기 위해 Job, Operation, Machine을 공통 단위로 쓴다.
- [PR-3/objective](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 유한 작업 집합에서는 makespan 최소화로 시작하고, Q-Time 위반 처리 방침을 독립적으로 검토할 수 있게 목적함수를 분리한다.
- [PR-3/processing](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 초기 실험에서는 사전 구성한 배치를 Job 하나로 처리하고 공용 무한 버퍼와 이동 시간 0을 유지해 배치 편성과 운반 결정을 분리한다.
- [PR-3/scheduling](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 같은 생산 환경에서 사전 스케줄 실행과 동적 정책을 비교할 수 있도록 두 방식을 설계 범위에 둔다.

_기본 브랜치의 [지식 원본](https://github.com/cryscham123/semiconduct_scheduling/tree/main/knowledge)과 병합된 결정에서 갱신합니다. 직접 작성하는 내용은 자동 영역 밖에 남겨 주세요._
<!-- team-wiki:end -->
