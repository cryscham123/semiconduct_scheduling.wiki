<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki) · 도메인 지식

# 작업 하나가 공장을 지나는 과정

작업, 공정, 설비의 관계를 한 사례로 이해하고 재방문과 재가공이 일정에 어떤 차이를 만드는지 살펴본다.

## 작업을 공정으로 나누기

가령 한 묶음의 제품이 **가공 → 검사 → 가공** 순서로 이동한다고 하자. 이 예시는 용어를 설명하기 위한 가상의 경로다.

| 용어 | 예시에서 가리키는 대상 | 일정에 기록할 내용 |
| --- | --- | --- |
| Job · 작업 | 공장에 들어온 제품 묶음 하나 | 거쳐야 할 공정 순서 |
| Operation · 공정 | 첫 가공, 검사, 두 번째 가공 각각 | 앞 공정의 완료 여부와 사용 가능한 설비 |
| Machine · 설비 | 실제로 한 공정을 수행하는 장비 한 대 | 언제 어떤 작업을 처리하는지 |

가공 설비가 여러 대라면 먼저 해당 공정을 수행할 수 있는 설비를 추린다. 그중 어느 한 대를 사용할지, 다른 작업과 경합하면 무엇을 먼저 가공할지 정해야 한다. 초기 모델에서 설비 한 대는 한 번에 한 Job을 처리한다.

[K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정

## 같은 설비군을 두 번 방문할 때

첫 가공이 끝나면 검사를 거쳐 두 번째 가공을 위해 같은 설비군을 다시 찾는다. 이런 **재진입**은 공정 목록에 두 방문을 순서대로 적으면 표현할 수 있다.

검사 결과에 따라 앞 공정으로 돌아가야 한다면 어떤 결과가 나왔을 때 돌아갈지, 반복을 언제 끝낼지 정해야 한다. 이런 **재가공**과 확률적 분기는 아직 확장 후보에 속한다.

[K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-006](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-006.json) 확장 후보

## 기다린 시간을 어디서부터 잴까?

첫 가공이 끝나는 순간부터 검사가 시작되는 순간까지를 한 구간으로 볼 수 있다. 이 구간에 허용된 최대 시간이 있다면 검사를 기다린 시간이 그 한도를 넘었는지 확인한다. 이때의 공정 간 시간 제약이 Q-Time이다.

대기 공간이 충분해도 시간이 지나면 위반이 생길 수 있다. 위반 이후의 처리 방법은 [일정 평가와 Q-Time](Team-Design-evaluation)에서 다룬다.

[K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-009](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-009.json) 미결 질문

## 근거 자료

- [S-001 · 범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)
- [S-002 · 기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)
- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
