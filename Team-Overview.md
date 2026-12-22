<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki) · 프로젝트 개요

# 어떤 생산 일정을 비교하려는가?

일반 생산 문제와 반도체 공정을 같은 시뮬레이터에서 비교하려는 이유와 초기 범위를 살펴본다.

## 설비가 비었을 때 무엇을 먼저 가공할까?

대기 중인 작업 두 개가 같은 설비를 사용할 수 있다고 하자. 하나를 먼저 고르면 다른 하나는 기다리거나, 허용된 다른 설비로 가야 한다. 지금 내린 결정이 다음 공정의 시작 시각까지 바꾼다. 이 선택을 반복할 때 **어떤 일정이 전체 작업을 더 빨리 끝내는지** 비교하는 것이 출발점이다.

유연 잡숍 스케줄링(FJSP)을 기본으로 삼는다. 작업이 따라야 하는 공정 순서와 각 공정에서 쓸 수 있는 설비를 입력으로 표현하면, 일반 생산 사례와 같은 설비군을 여러 번 방문하는 반도체 공정을 같은 용어로 설명할 수 있다.

[K-001](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-001.json) 설계 목표 · [K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향 · [K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준

## 처음 비교할 두 방식

| 일정은 언제 정하는가? | 시뮬레이터가 할 일 |
| --- | --- |
| 실행 전 | 미리 만든 일정에 따라 공정을 진행하며 결과를 기록한다. |
| 실행 중 | 설비와 작업의 현재 상태를 정책에 전달하고, 선택된 행동을 실행한다. |

두 방식 모두 작업 수가 정해진 문제부터 다룬다. 첫 비교 기준은 마지막 작업이 끝나는 시각인 **makespan**이다. 어떤 정보를 정책에 미리 보여 줄지는 비교 전에 정해야 한다.

[K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향 · [K-008](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-008.json) 초기 기준

## 초기 범위와 확장 방향

처음에는 배치를 미리 구성하고 공정 사이의 이동 시간은 0으로 둔다. 이렇게 하면 설비에 어떤 작업을 배정할지에 집중할 수 있다. 운반 차량 배차와 유한 버퍼는 보류한 상태다.

**기능 제안**으로는 실행 이력을 이용한 3D 재생이 있다. 과거 실험을 다시 돌리지 않고 원하는 시점의 설비 상태와 대기 작업을 확인하는 용도다. 화면에서 이동 장면을 그려도 초기 모델의 계산 시간에는 운반 시간을 더하지 않는다.

[K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 · [K-011](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-011.json) 기능 제안

## 근거 자료

- [S-001 · 범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)
- [S-002 · 기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)
- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
