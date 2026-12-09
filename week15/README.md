[전체 목차](../README.md) · [← 14주차](../week14/README.md) · [최종 엔진 아키텍처 문서 →](../docs/Macaw_Engine_Architecture.md)

# 15주차 · SOUL CARVER (게임잼 · GAS · Player Combat)

![Week 15](https://img.shields.io/badge/Week-15%20Game%20Jam-7f1d1d?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-GAS%20%C2%B7%20AnimGraph%20%C2%B7%20XInput%2FDS4%20%C2%B7%20AsyncLoad-ef4444?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-140-blue?style=flat-square)
![Tests](https://img.shields.io/badge/GAS%20Regression-70%20PASS%20%2F%200%20FAIL-2ea44f?style=flat-square)

> [!TIP]
> **핵심 성과:** 14주간 발전시켜 온 자체 **Macaw 엔진**으로 완성한 Action RPG **「SOUL CARVER」**에서 **본인 커밋 140건**으로 경량 GAS·태도/해머 전투·무기별 Anim Graph·Xbox/DS4 게임패드·보스전 락온·점진 로더(`FSceneLoadJob`)·씬 전환 에셋 캐시 유지까지 구현했으며, 최종 **`Tests/GAS/GASChecks.cpp` 70 PASS / 0 FAIL / 0 SKIP**을 달성했습니다.  
> 씬에 따라 **Field(쿼터뷰 핵앤슬래시 · 해머 전용)**와 **BossArena(3인칭 보스전 · 태도 전용 · 보스 '미켈라의 칼날 말레니아')**로 전투 스타일이 전환됩니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [tiresomenist/GTLWeek15Team3](https://github.com/tiresomenist/GTLWeek15Team3) | 공개 | [1b55492](https://github.com/tiresomenist/GTLWeek15Team3/tree/1b55492ec8379d98ab897ea2b52e1071abeb4a9c) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week15_GTLWeek15Team3](https://github.com/KangIn-TechLab-Archive/Week15_GTLWeek15Team3) · [발표자료 (Canva)](https://canva.link/th7ta39h6nrvotn)

## 핵심 내용

- UE Gameplay Ability System(GAS) 경량 이식 및 공통 `CharacterBase` 전투 기반
- 태도(야도)·해머(그라지) 플레이어 전투, 무기별 Anim Graph, Xbox/DualShock 4 게임패드, 패키징 게임 UX
- *(팀원 구현)* 보스 말레니아 스킬·AI(이동헌), 레벨 디자인·몬스터 AI·씬 전환(고민수), UI/HUD·컷신·크레딧·데모(이기현)

## 내 기여

15주차에서 본인 작성 커밋 **140건**을 통해 **경량 GAS 기반 → 태도·해머 전투 시스템 → Anim Graph·포즈 블렌딩 → Xbox/DS4 게임패드·보스전 락온 → 패키징 게임 UX·로딩 최적화**까지 플레이어 측 전 영역을 담당했으며, 최종 `Tests/GAS/GASChecks.cpp` 기준 **70 PASS / 0 FAIL / 0 SKIP**을 달성했습니다.

### 1. 경량 GAS(Gameplay Ability System) 기반 구축 및 `PlayerState` 소유 ASC

- **구현 목적:** 공격·피격·패링·회피·슈퍼아머·기절·사망·부활 규칙을 스킬마다 `bool` 분기로 중복 작성하지 않고, Ability / Effect / Tag / Attribute / GameplayCue로 책임 분리하고자 했습니다.
- **설계와 동작:** `APlayerState`가 `UAbilitySystemComponent`를 소유하고, 공통 `UCharacterBaseAttributeSet`을 상속한 단일 `UHunterAttributeSet`(HP·Spirit·SpiritLevel·Stamina)으로 씬 전환·재빙의 시에도 장비·수치·색 유지 시간·사망 상태를 복원합니다.
- 근거: [GAS 기반 병합](https://github.com/tiresomenist/GTLWeek15Team3/commit/2c0de771) · [단일 AttributeSet·ASC 이전](https://github.com/tiresomenist/GTLWeek15Team3/commit/35082903) · [PlayerState 소유 ASC 전환](https://github.com/tiresomenist/GTLWeek15Team3/commit/ab9ee2e9) · [Tests/GAS 분리](https://github.com/tiresomenist/GTLWeek15Team3/commit/a79561c1)

### 2. 태도·해머 GAS 전투, 패링·지연 6타 수명 분리, 말레니아 출혈 통합

- **구현 목적:** 태도는 적 공격을 읽어 반격하는 정교한 타이밍 전투를, 해머는 이동·3단계 차지·슈퍼아머·회전 공격과 머리 기절을 중심으로 한 묵직한 핵앤슬래시 전투를 구현하고자 했습니다.
- **설계와 동작:**
  - 피해 수신 시 `UHunterAttributeSet::PostGameplayEffectExecute`가 Damage를 임시 보관 후 0으로 비우고 현재 동작에 `TryDefend()`를 요청해 재진입 피해 버그를 막았습니다.
  - 간파베기(147, 34f)·거합 발도(155, 22f) 패링 성공 시 색 1칸 승급 및 모션 종료까지 무적(`GE_YadoCounterProtection`)을 부여하고, 발도 반격 명중 시 0.70·0.82초 흰 X자 검격 리본(`UHunterVfx`) 후 1초 뒤부터 지연 **6타**를 독립 수명 `GA_HunterAfterCuts`로 실행합니다.
  - 보스전은 일반 피격 무적을 끄되(`State.Hunter.HitProtectionDisabled`) 패링 무적은 유지했고, 말레니아 기본 공격과 출혈 폭발(최대 HP 40%)을 단일 피해 GE·방어 판정으로 통합했습니다.
  - 해머는 Q/W/E 포인터 조작, 3단계 차지(0.8s/1.6s)·슈퍼아머·판정 박스 2배·차지 피해 2배·머리 3중첩 기절(2.5초)을 구현했습니다.
- **해결한 문제:** 지연 참격 타이머를 원래 동작 GA 안에 두면 다음 연계 시 끊기던 문제를 `GA_HunterAfterCuts` 수명 분리로 해결했고, 날아차기(128)→내려찍기(138) 시 차인 대상 쪽으로 액터를 회전(`AimPlunge`)시켜 빗나감을 줄였습니다.
- 근거: [타격·방어·지연 참격 수명 분리](https://github.com/tiresomenist/GTLWeek15Team3/commit/82b3989c) · [거합 몸 패링·지연 6타](https://github.com/tiresomenist/GTLWeek15Team3/commit/07e1f033) · [X자 검격 리본 Cue](https://github.com/tiresomenist/GTLWeek15Team3/commit/4377e8a8) · [출혈 폭발 방어 판정 통합](https://github.com/tiresomenist/GTLWeek15Team3/commit/4acb20e8) · [해머 GAS 판정·슈퍼아머](https://github.com/tiresomenist/GTLWeek15Team3/commit/3c977a30) · [해머 판정·차지 강화·R3 락온·패링 무적](https://github.com/tiresomenist/GTLWeek15Team3/commit/da31621f)

### 3. 무기별 Anim Graph·포즈 블렌딩 및 Sound Notify → GameplayCue 이관

- **구현 목적:** 스킬 진입·연계·이동 복귀·피격·잡기·사망 전환 시 포즈 튐을 제거하고, 클립 사운드도 GAS 연출 경로로 통일하고자 했습니다.
- **설계와 동작:** 태도·해머 각각의 무기별 Anim Graph와 Idle/Walk 2D BlendSpace를 구축해 전투·피격·사망 포즈를 통합했고, 클립 사운드 키를 Sound Notify → GA → GameplayCue(Sound 에셋) 경로로 전환했습니다.
- 근거: [무기별 Anim Graph·2D BlendSpace](https://github.com/tiresomenist/GTLWeek15Team3/commit/d203bf9e) · [스킬 진입·연계 포즈 블렌딩](https://github.com/tiresomenist/GTLWeek15Team3/commit/d65cf1ba) · [전투·피격·잡기·사망 포즈 통합](https://github.com/tiresomenist/GTLWeek15Team3/commit/d0bf4323) · [Sound Notify → GameplayCue 전환](https://github.com/tiresomenist/GTLWeek15Team3/commit/c393b6b8)

### 4. Xbox/DualShock 4 게임패드 통합, 보스전 락온, 패키징 게임 UX·로딩 최적화

- **구현 목적:** 키보드·마우스와 콘솔 패드를 끊김 없이 전환하며 플레이하고, 패키징 실행 파일에서 검은 화면·응답 없음·씬 전환 재로딩 지연을 해소하고자 했습니다.
- **설계와 동작:**
  - 플랫폼 계층(`Window.cpp`)에서 Xbox XInput(0~3 슬롯 핫플러그)과 DualShock 4 Raw Input HID(`WM_INPUT`)를 공통 가상 버튼 비트로 통일해 전투 로직이 입력 장치에 무관하게 동작하도록 구성했습니다.
  - BossArena 전용 락온(패드 `R3` / 키보드 `0`, 말레니아 최우선, 스프링암 yaw 보간, HUD 최상단 흰 원 마커)과 UI 아이콘 전환용 Lua API(`Input.GetLastDevice`, `Input.GetPadType`)를 노출했습니다.
- **해결한 문제:** 시작 맵을 동기 로드할 때 발생하던 흰 사각형·검은 화면·응답 없음을 워커 스레드 파싱 기반 점진 로더(`FSceneLoadJob`)와 선행 타이틀 렌더링으로 해결했고, 패키징 게임 일반 씬 전환 시 `ReleaseLevelCaches()`로 Field 에셋 전체를 재로딩하던 병목을 캐시 유지로 개선했습니다.
- 근거: [Xbox·DS4 태도 입력](https://github.com/tiresomenist/GTLWeek15Team3/commit/9848c40c) · [해머·메뉴 패드 입력](https://github.com/tiresomenist/GTLWeek15Team3/commit/500a7cdb) · [핫플러그 패드 인식](https://github.com/tiresomenist/GTLWeek15Team3/commit/df09c868) · [ESC 일시정지·전체화면](https://github.com/tiresomenist/GTLWeek15Team3/commit/3c4ca4d4) · [시작 로딩 타이틀 표시](https://github.com/tiresomenist/GTLWeek15Team3/commit/53cc8c9b) · [시작 맵 점진 로더](https://github.com/tiresomenist/GTLWeek15Team3/commit/28d18ef5) · [씬 전환 에셋 캐시 유지](https://github.com/tiresomenist/GTLWeek15Team3/commit/e51cd81f)
