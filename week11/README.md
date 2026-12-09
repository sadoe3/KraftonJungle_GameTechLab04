[전체 목차](../README.md) · [← 10주차](../week10/README.md) · [12주차 →](../week12/README.md)

# 11주차 · Anim Graph · Pose Blending · Anim Notify

![Week 11](https://img.shields.io/badge/Week-11-14532d?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-AnimGraph%20%C2%B7%20BlendSpace1D%20%C2%B7%20Notify-22c55e?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-33-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 스켈레탈 애니메이션의 Bone별 포즈 블렌딩, `BlendSpace1D`, Anim Graph 실행 컨텍스트, 그리고 `AnimNotify` / `AnimNotifyState`·Lua 콜백 연동을 구현한 11주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [ppika-chu/week11_team6](https://github.com/ppika-chu/week11_team6) | 공개 | [f424318](https://github.com/ppika-chu/week11_team6/tree/f424318b6b9b0836dab3b803e9e367450e50fd25) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week11_week11_team6](https://github.com/KangIn-TechLab-Archive/Week11_week11_team6)

## 핵심 내용

- Bone별 Pose 가중 혼합, `BlendSpace1D`, Anim Graph 실행 흐름
- `AnimNotify` / `AnimNotifyState` 구간 검출·저장·에디터 편집·Lua 콜백 연동
- *(팀원 구현)* Animation Sequence 데이터, Root Motion, State Machine, GPU Skinning

## 내 기여

**포즈 블렌딩과 `BlendSpace1D`**, **Anim Graph 컨텍스트와 `AnimNotify`/`AnimNotifyState` 파이프라인**, **Reflection/Lua Named Notify 연동 및 투구 시연 씬**을 구현했습니다.

### 1. Bone별 가중 Pose Blending 및 `BlendSpace1D`

- **구현 목적:** 서로 다른 애니메이션 클립을 부드럽게 보간하고, 속도 등 1차원 파라미터에 따라 자연스럽게 포즈를 혼합하고자 했습니다.
- **설계와 동작:** Bone별 가중 포즈 혼합과 최단 경로 쿼터니언 회전 보간을 구현하고, `BlendSpace1D` 샘플 선택·진행률 갱신·샘플별 재생 시간 계산을 `BlendSpace Player` 및 State 포즈 입력에 연결했습니다.
- 근거: [Bone별 Pose 혼합·최단경로 회전](https://github.com/ppika-chu/week11_team6/commit/f69b87e) · [BlendSpace1D 구성·혼합](https://github.com/ppika-chu/week11_team6/commit/4866239) · [BlendSpace 진행률·재생 시간](https://github.com/ppika-chu/week11_team6/commit/b0d7bab) · [BlendSpace Player·State 연결](https://github.com/ppika-chu/week11_team6/commit/76c06ad)

### 2. Anim Graph 실행 컨텍스트 및 `AnimNotify` / `AnimNotifyState`

- **구현 목적:** 포즈 계산 결과에 맞춰 정확한 프레임 시점의 단발 이벤트(`AnimNotify`)와 구간 이벤트(`AnimNotifyState` Begin/Tick/End)를 전달하고, 에디터에서 편집·저장할 수 있게 했습니다.
- **설계와 동작:** Graph 실행 컨텍스트에서 블렌드 가중치와 함께 Notify를 수집·전달하고, `SetPosition` 시 Seek Notify 즉시 전달, `NotifyState` 활성 목록 관리, 에셋 직렬화(재임포트 시 배치 보존), Animation Viewer 편집 UI를 연결했습니다.
- **해결한 문제:** 포즈 확정 전 Notify가 먼저 발화되거나 재임포트 시 기존 Notify 배치가 유실되던 문제를 수정했습니다.
- 근거: [Notify 데이터·구간 검출·Queue](https://github.com/ppika-chu/week11_team6/commit/9d3129a) · [Pose 확정 후 Notify 전달](https://github.com/ppika-chu/week11_team6/commit/055f9af) · [NotifyState Begin/Tick/End](https://github.com/ppika-chu/week11_team6/commit/7500464) · [Notify 에셋 저장·재임포트 보존](https://github.com/ppika-chu/week11_team6/commit/1a217b6) · [Animation Viewer Notify 편집](https://github.com/ppika-chu/week11_team6/commit/a27bfc0)

### 3. `void()` Reflection · Named Notify · Lua 콜백 및 시연

- **구현 목적:** C++ 하드코딩 없이 Custom `AnimInstance`와 Lua 스크립트에서 애니메이션 타이밍 이벤트를 받아 게임플레이(예: 투구 시 야구공 스폰)를 구동할 수 있도록 했습니다.
- **설계와 동작:** `void()` 함수 Reflection 등록·호출을 추가해 Named Notify를 등록 함수 및 Lua 콜백으로 연결하고, 에디터에서 Default/SingleNode/Custom `AnimInstance` 선택과 PIE 복원을 구현했습니다.
- 근거: [void() Reflection 등록·호출](https://github.com/ppika-chu/week11_team6/commit/c6324b1) · [Named Notify 함수 호출](https://github.com/ppika-chu/week11_team6/commit/f79cca6) · [Custom AnimInstance 저장·PIE 복원](https://github.com/ppika-chu/week11_team6/commit/7473df2) · [투구 Named Notify Lua 콜백](https://github.com/ppika-chu/week11_team6/commit/fc54ada) · [투구 Notify 시연 씬](https://github.com/ppika-chu/week11_team6/commit/781293c)
