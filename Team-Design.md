<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/semiconduct_scheduling/wiki) · 설계서

# 시뮬레이션 엔진은 작업을 어떻게 진행할까?

공정 순서와 설비 상태를 바탕으로 엔진이 가능한 행동을 정하고 정책이 하나를 고르는 과정을 따라간다.

## 설비 한 대가 비는 순간

설비가 가공을 마치면 다음 작업을 정할 수 있다. 대기 중인 Job마다 다음 공정이 다르므로, 이 설비가 처리할 수 있는 공정인지 먼저 확인한다. 실행할 수 있는 선택지를 만드는 역할은 엔진이, 그중 하나를 고르는 역할은 정책이 맡는 설계다.

```mermaid
flowchart TD
    A["현재 공정과 설비 상태"] --> B["엔진이 실행 가능한 배정 후보를 계산"]
    B --> C["정책이 후보 중 하나를 선택"]
    C --> D["엔진이 셋업과 가공을 진행"]
    D --> E["완료 시각과 다음 공정을 기록"]
    E --> F{"모든 작업이 끝났는가?"}
    F -->|아니요| A
    F -->|예| G["실행 이력으로 일정 평가"]
```

그림은 동적 정책이 배정할 수 있는 작업을 찾은 경우를 보여 준다. 사전 스케줄 평가에서는 미리 작성한 일정이 배정 순서를 제공한다.

[K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정 · [K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향

## 배정이 끝나도 바로 가공할 수 없는 이유

앞서 처리하던 제품과 새 제품의 유형에 따라 준비에 필요한 셋업 시간이 달라진다. 똑같은 작업을 같은 설비에 보내더라도 직전에 어떤 작업을 했는지에 따라 완료 시각이 달라질 수 있다.

셋업 시간은 이전 작업과 다음 작업의 유형에 따라 정한다. 고장·수리와 예방보전은 기존 Weibull 고장 모델과 임계값·MTTF 기반 보전 방식을 출발점으로 둔다. 공용 무한 버퍼를 사용하고 이동 시간은 0으로 둔다. 유한 버퍼, AGV와 OHT 배차는 보류한다. 도착·가공·셋업·수리 시간의 변동을 적용할 범위는 실험별로 검토한다.

[K-004](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-004.json) 초기 가정

## 다음 공정으로 넘어갈 때

순서가 정해져 있으면 완료한 공정의 다음 항목을 찾는다. 같은 설비군에 다시 가더라도 공정 순번으로 방문을 구별할 수 있다. 시간 제약이 있는 구간에는 다음과 같은 설계를 검토하고 있다.

순차 경로에서 같은 설비군을 다시 방문하는 경우는 공정 목록으로 표현할 수 있다. 선행 공정과 후속 공정을 잇는 전이(Transition)에 최소·최대 시간 간격을 두는 방향을 검토한다. 선행 공정의 완료부터 후속 공정의 시작까지 허용하는 간격을 정의하면 특정 공정 쌍에만 시간 제한을 둘 수 있다.

여러 선행 공정의 완료를 기다리는 합류나 검사 결과에 따른 분기가 필요해지면 경로 표현도 다시 검토해야 한다. 그래프 도입 여부는 열려 있다.

[K-003](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-003.json) 초기 가정 · [K-005](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-005.json) 설계 방향 · [K-006](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-006.json) 확장 후보

## 정책을 비교하기 전에 정할 것

- 작업을 배정할 수 있는 상황에서 정책이 일부러 기다려도 되는가?
- 미래 작업의 도착 시각을 어느 시점부터 알려 줄 것인가?

이 조건에 따라 정책이 선택할 수 있는 행동과 활용할 정보가 달라진다. [비교 실험 계획](Team-Research)에서 엔진 성능과 정책 성능을 각각 어떻게 볼지 정리했다.

[K-007](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-007.json) 설계 방향 · [K-010](https://github.com/cryscham123/semiconduct_scheduling/blob/main/knowledge/K-010.json) 선정 보류

## 근거 자료

- [S-001 · 범용 스케줄링과 벤치마크 선정 방향](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-001.md)
- [S-002 · 기본 생산 모델과 확장 범위](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-002.md)
- [S-003 · 공정 전이와 Q-Time 위반을 둘러싼 설계 쟁점](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-003.md)
- [S-004 · 기존 시뮬레이터의 동작과 한계](https://github.com/cryscham123/semiconduct_scheduling/blob/main/sources/S-004.md)
<!-- team-wiki:end -->
