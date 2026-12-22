<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki) · 설계서

# 일정 평가와 Q-Time

전체 완료 시각을 줄이는 목표와 공정 간 허용 시간을 초과한 작업의 처리 문제를 함께 살펴본다.

## 일정 전체를 평가하는 기준

작업 A가 먼저 끝나고 작업 B가 가장 늦게 끝났다면, 이 일정의 makespan은 B가 끝난 시각이다. A의 완료 시각만 앞당겨도 B의 완료 시각이 그대로라면 makespan은 달라지지 않는다.

작업 수가 정해진 문제에서는 마지막 Job의 완료 시각인 makespan을 최소화하는 단일 목적함수로 시작한다. 엔진이 기록한 결과와 해의 점수를 계산하는 함수를 분리해 평가 기준을 교체할 수 있게 한다. 납기 지연이나 Q-Time 위반을 측정하더라도 기본 점수에 자동으로 더하지 않는다.

[K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준

## 마지막 작업이 빨리 끝나도 남는 문제

두 일정에서 마지막 작업이 같은 시각에 끝났다고 하자. 한 일정에서는 특정 작업이 두 공정 사이에서 오래 기다려 Q-Time을 넘겼고 다른 일정에서는 한도를 지켰을 수 있다. makespan만 보면 두 일정은 동점이다. 이때 다음 두 질문에 각각 답해야 한다.

| 판단 시점 | 정해야 할 내용 | 검토 중인 선택지 |
| --- | --- | --- |
| 시뮬레이션 실행 중 | 위반한 작업을 어떻게 처리할까? | 계속 가공, 재가공, 폐기 |
| 일정 평가 시 | 이 일정을 허용하고 어떤 점수를 줄까? | 허용 여부를 우선 결정하고, 허용할 경우 초과 시간에 어떤 불이익을 줄지 검토 |

**두 결정 모두 미결이다.** 작업을 계속 진행하면서 위반 횟수와 초과 시간만 기록하자는 안이 있다. 이 안에서는 위반의 규모를 관찰한 뒤 점수 반영 방식을 논의할 수 있다.

[K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준 · [K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) 미결 질문

## 이전 구현을 읽을 때

기존 프로젝트의 유전 알고리즘은 평균 초과 시간과 makespan을 정규화한 뒤 가중합했다. 새 설계의 출발점은 유한한 작업 집합의 makespan이다. 두 결과를 비교하려면 어떤 값이 점수에 들어갔는지 먼저 확인해야 한다.

[K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준 · [K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) 미결 질문

## 근거 자료

- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
