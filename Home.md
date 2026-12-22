Welcome to the semiconduct_scheduling wiki!


<!-- team-wiki:start -->
## 반도체 공정 스케줄링

[3D 지식 그래프](https://cryscham123.github.io/semiconduct_scheduling/) · [저장소](https://github.com/cryscham123/semiconduct_scheduling) · [목표](https://github.com/cryscham123/semiconduct_scheduling/milestones) · [업무](https://github.com/cryscham123/semiconduct_scheduling/issues) · [변경 제안](https://github.com/cryscham123/semiconduct_scheduling/pulls)

### 어디부터 읽을까?

| 문서 | 읽고 나면 알 수 있는 것 |
| --- | --- |
| [어떤 생산 일정을 비교하려는가?](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Overview) | 일반 생산 문제와 반도체 공정을 같은 시뮬레이터에서 비교하려는 이유와 초기 범위를 살펴본다. |
| [작업 하나가 공장을 지나는 과정](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Domain) | 작업, 공정, 설비의 관계를 한 사례로 이해하고 재방문과 재가공이 일정에 어떤 차이를 만드는지 살펴본다. |
| [시뮬레이션 엔진은 작업을 어떻게 진행할까?](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Design) | 공정 순서와 설비 상태를 바탕으로 엔진이 가능한 행동을 정하고 정책이 하나를 고르는 과정을 따라간다. |
| [일정 평가와 Q-Time](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Design-evaluation) | 전체 완료 시각을 줄이는 목표와 공정 간 허용 시간을 초과한 작업의 처리 문제를 함께 살펴본다. |
| [벤치마크 후보와 비교 실험 계획](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Research) | 같은 생산 문제에서 알고리즘을 비교하려면 어떤 데이터와 실행 조건을 맞춰야 하는지 정리한다. |

<details>
<summary>결정 이력과 근거 PR</summary>

- [PR-3/model](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 일반 생산 문제와 반도체 사례를 함께 다루기 위해 Job, Operation, Machine을 공통 단위로 쓴다.
- [PR-3/objective](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 유한 작업 집합에서는 makespan 최소화로 시작하고, Q-Time 위반 처리 방침을 독립적으로 검토할 수 있게 목적함수를 분리한다.
- [PR-3/processing](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 초기 실험에서는 사전 구성한 배치를 Job 하나로 처리하고 공용 무한 버퍼와 이동 시간 0을 유지해 배치 편성과 운반 결정을 분리한다.
- [PR-3/scheduling](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 같은 생산 환경에서 사전 스케줄 실행과 동적 정책을 비교할 수 있도록 두 방식을 설계 범위에 둔다.

</details>

_기본 브랜치의 [지식 원본](https://github.com/cryscham123/semiconduct_scheduling/tree/main/knowledge)과 병합된 결정에서 갱신합니다. 직접 작성하는 내용은 자동 영역 밖에 남겨 주세요._
<!-- team-wiki:end -->
