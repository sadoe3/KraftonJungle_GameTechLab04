[전체 목차](../README.md) · [← 8주차](../week08/README.md) · [10주차 →](../week10/README.md)

# 9주차 · Collision · Camera Manager

![Week 09](https://img.shields.io/badge/Week-09-14532d?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-CameraManager%20%C2%B7%20SpringArm-22c55e?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-43-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> UE 스타일의 `APlayerCameraManager`·Camera Modifier·`USpringArmComponent`와 Shape Collision 기반 게임플레이 씬을 구현한 9주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [sadoe3/TechLab_Week9_Team8](https://github.com/sadoe3/TechLab_Week9_Team8) | 공개 | [5ef00cf](https://github.com/sadoe3/TechLab_Week9_Team8/tree/5ef00cfd955b4a56f8f85c6ead0705119aa9ac0a) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week09_TechLab_Week9_Team8](https://github.com/KangIn-TechLab-Archive/Week09_TechLab_Week9_Team8)

## 핵심 내용

- UE 스타일 `FMinimalViewInfo`, `APlayerCameraManager`, 우선순위 기반 `UCameraModifier`
- `USpringArmComponent` (위치·회전 랙, Substep 안정화, 충돌 프로브, 절대 회전)
- Shape Collision, Delegate, Lua 스크립트 기반 주행·장애물 미니게임

## 내 기여

**UE 스타일 Player Camera Manager & Camera Modifier**, **SpringArm(위치·회전 랙, Substep, 충돌 프로브)**, 그리고 **속도 연동 FOV·씬 연출/버그 수정**을 담당했습니다.

### 1. `APlayerCameraManager`와 우선순위 기반 `CameraModifier`

- **구현 목적:** 카메라 위치·회전·FOV 계산을 액터/뷰포트에서 분리하고, 카메라 셰이크·FOV 변화·연출 효과를 우선순위 체인으로 합성할 수 있는 확장 구조를 마련했습니다.
- **설계와 동작:** UE 스타일 `FMinimalViewInfo`와 액터 카메라 계산 경로를 추가하고, `APlayerCameraManager`를 월드·렌더링 파이프라인에 연결했습니다. 우선순위 정렬과 안전한 수명 관리를 갖춘 `CameraModifier`를 구현했습니다.
- 근거: [ViewInfo·Actor 카메라 계산](https://github.com/sadoe3/TechLab_Week9_Team8/commit/d802183) · [PlayerCameraManager 월드·렌더 통합](https://github.com/sadoe3/TechLab_Week9_Team8/commit/f5dce00) · [우선순위 CameraModifier](https://github.com/sadoe3/TechLab_Week9_Team8/commit/1aa8807)

### 2. `USpringArmComponent` — 위치/회전 랙, Substep, 충돌 프로브

- **구현 목적:** 3인칭 추적 카메라가 캐릭터 움직임을 부드럽게 따라가면서 벽·장애물에 파고들지 않도록 스프링암 컴포넌트를 구현했습니다.
- **설계와 동작:** `USpringArmComponent`, SceneComponent 절대 회전(`bAbsoluteRotation`), 위치·회전 랙(Camera Lag), 충돌 프로브(Collision Probe)를 단계적으로 구현했습니다.
- **해결한 문제:** 후진 시 카메라 위치 랙이 비정상적으로 튀는 현상과 회전 랙 중 오브젝트가 떨리는(shake) 문제를 진단하고, **Substep 보간**을 위치·회전 랙에 적용해 프레임레이트 변동에도 안정적인 추적감을 확보했습니다. 또한 속도 연동 FOV와 CSM 버그를 함께 수정했습니다.
- 근거: [SpringArm 초기 구현](https://github.com/sadoe3/TechLab_Week9_Team8/commit/3eb9cc5) · [Camera Lag 구현](https://github.com/sadoe3/TechLab_Week9_Team8/commit/73b0369) · [충돌 프로브 구현](https://github.com/sadoe3/TechLab_Week9_Team8/commit/d06bd99) · [회전 랙 떨림 수정](https://github.com/sadoe3/TechLab_Week9_Team8/commit/1e1f93e) · [후진 위치 랙 수정](https://github.com/sadoe3/TechLab_Week9_Team8/commit/8d603d1) · [위치·회전 랙 Substep 추가](https://github.com/sadoe3/TechLab_Week9_Team8/commit/89eb39f)
