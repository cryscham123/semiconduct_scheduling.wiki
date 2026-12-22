Welcome to the semiconduct_scheduling wiki!


<!-- team-wiki:start -->
## 반도체 공정 스케줄링

[3D 지식 그래프](https://cryscham123.github.io/semiconduct_scheduling/) · [저장소](https://github.com/cryscham123/semiconduct_scheduling) · [목표](https://github.com/cryscham123/semiconduct_scheduling/milestones) · [업무](https://github.com/cryscham123/semiconduct_scheduling/issues) · [변경 제안](https://github.com/cryscham123/semiconduct_scheduling/pulls)

### 문서 목록

| 순서 | 문서 | 주요 내용 |
| ---: | --- | --- |
| 01 | [프로젝트 개요](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Overview) | 비교 목표, 초기 모델의 범위, 성공 기준과 미결 사항 |
| 02 | [도메인 지식 · 생산 스케줄링](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Domain) | Job·Operation·Machine, 재진입과 재가공, 공정 간 시간 제약 |
| 03 | [시뮬레이션 엔진 설계서](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Design) | 설비 배정, 셋업, 공정 전이와 정책의 선택 범위 |
| 04 | [일정 평가 및 Q-Time 설계서](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Design-evaluation) | Makespan 산정, Q-Time 위반 판정과 점수 반영 방안 |
| 05 | [벤치마크 조사 및 비교 실험 계획서](https://github.com/cryscham123/semiconduct_scheduling/wiki/Team-Research) | 데이터셋 후보, 비교 조건과 성능 지표 |

<details>
<summary>결정 이력과 근거 PR</summary>

- [PR-3/model](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 일반 생산 문제와 반도체 사례를 함께 다루기 위해 Job, Operation, Machine을 공통 단위로 쓴다.
- [PR-3/objective](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 유한 작업 집합에서는 makespan 최소화로 시작하고, Q-Time 위반 처리 방침을 독립적으로 검토할 수 있게 목적함수를 분리한다.
- [PR-3/processing](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 초기 실험에서는 사전 구성한 배치를 Job 하나로 처리하고 공용 무한 버퍼와 이동 시간 0을 유지해 배치 편성과 운반 결정을 분리한다.
- [PR-3/scheduling](https://github.com/cryscham123/semiconduct_scheduling/pull/3) — 같은 생산 환경에서 사전 스케줄 실행과 동적 정책을 비교할 수 있도록 두 방식을 설계 범위에 둔다.

</details>

_기본 브랜치의 [지식 원본](https://github.com/cryscham123/semiconduct_scheduling/tree/main/knowledge)과 병합된 결정에서 갱신합니다. 직접 작성하는 내용은 자동 영역 밖에 남겨 주세요._
<!-- team-wiki:end -->
