# Macaw Engine · Technical Architecture & Subsystem Reference (WEEK15+)

**대상 프로젝트:** `GTLWeek15Team3` — Action RPG **「SOUL CARVER」** (Macaw Engine 최종 통합본)  
**기준 커밋:** `Develop` `1b55492e` (본인 최종 커밋 `e51cd81f`, 2026-12-07)  
**작성자:** CHOI KANG IN (`sadoe3`)

> 이 문서는 발표 자료가 아닌 **엔진 기술 문서**입니다. 빌드·실행 방법, 모듈 계층도와 프레임 루프, 그리고 본인이 담당한 핵심 서브시스템(GAS 전투, Anim Graph, 입력·게임패드·락온, 로딩·패키징 UX)의 설계와 검증 범위를 정리합니다.

---

## 1. 엔진 모듈 계층도 (Architecture & Dependency Hierarchy)

```mermaid
flowchart TD
    subgraph Application["Application & Presentation Layer"]
        EditorApp["Editor (PIE · Viewport · Details · Tools)"]
        GameApp["FGameApplication (Packaged Game · Fullscreen · PauseMenu)"]
    end

    subgraph Gameplay["Gameplay & GAS Layer (SOUL CARVER)"]
        GameMode["GameMode (Field / BossArena)"]
        PlayerState["APlayerState (ASC Owner · Snapshot Restore)"]
        Character["ATestCharacter (Hunter Pawn · Lock-on)"]
        GAS["Lightweight GAS (ASC · GA · GE · GameplayTag · AttributeSet · Cue)"]
        HunterCombat["HunterInput · ActionSelector · MoveRules · HunterVfx"]
        EnemyAI["Boss (Malenia) & Field Monsters AI (Team)"]
        UIHUD["AHUD · Lua HUD / Title / Pause / Cutscene (Team)"]
    end

    subgraph EngineCore["Engine Runtime Layer"]
        Engine["UEngine · World · Level · FSceneLoadJob (Async Parse + Budgeted Register)"]
        Anim["SkeletalMesh · AnimGraph · 2D BlendSpace · AnimNotify / SoundNotify"]
        Render["DirectX 11 Renderer · Forward+ · Shadow/CSM · PostProcess · Ribbon Trail"]
        Physics["PhysX Integration · Collision Query · Sweep"]
        Audio["Sound Asset · MCI / Audio Playback"]
        Script["Lua Scripting Bridge"]
    end

    subgraph PlatformCore["Core & Platform Layer"]
        Platform["Window (Win32 · XInput 0~3 · DS4 Raw Input HID · Mouse Capture)"]
        Core["UObject · Reflection · Serialization · TArray/TMap/TSet · Asset Cache"]
    end

    EditorApp --> Engine
    GameApp --> Engine
    GameApp --> Platform
    GameMode --> Engine
    Character --> PlayerState
    PlayerState --> GAS
    Character --> HunterCombat
    HunterCombat --> GAS
    GAS --> Anim
    GAS --> Render
    GAS --> Audio
    EnemyAI --> GAS
    UIHUD --> Script
    Script --> GAS
    Engine --> Anim
    Engine --> Render
    Engine --> Physics
    Engine --> Audio
    Engine --> Script
    Anim --> Core
    Render --> Core
    Physics --> Core
    Engine --> Platform
    Platform --> Core
```

---

## 2. 프레임 루프 및 입력 → 전투 → 렌더링 실행 흐름

```mermaid
sequenceDiagram
    participant Win as Window (Platform)
    participant Input as FHunterInput / ActionSelector
    participant Stance as GA_HunterStance (ASC)
    participant Move as GA_HunterMove / AfterCuts
    participant Attr as UHunterAttributeSet
    participant Anim as AnimGraph / Pose / Notify
    participant Vfx as GameplayCue / UHunterVfx / Render

    Win->>Input: Win32 Key/Mouse + XInput/DS4 PollGamepad -> Core::FInput::Pad
    Input->>Stance: Action(LogicalAction, Edge, Direction) + 선입력 버퍼
    Stance->>Move: TryActivateAbility / ContinuePhase (비용·태그 검사)
    Move->>Anim: 무기별 AnimGraph · 2D BlendSpace · 포즈 블렌딩 갱신
    Anim-->>Move: 타격 구간 AnimNotifyState / Sound Notify 전달
    Move->>Attr: 피해 GE 적용 (SetByCaller Damage)
    Attr->>Move: PostGameplayEffectExecute -> TryDefend() (패링·회피 판정)
    alt 패링 성공
        Move->>Stance: GE_YadoCounterEmpowered + GE_YadoCounterProtection + 색 승급
        Move->>Vfx: GameplayCue (패링음·이펙트 · 155 X자 검격 리본 + 지연 6타 예약)
    else 피격
        Attr->>Stance: HP 차감 · GE_HunterHitStun(0.45s) · 사망 시 GE_HunterDead
    end
    Vfx->>Win: DX11 프레임 렌더 + HUD (Stamina/Spirit/LockOnMarker)
```

---

## 3. 빌드 및 실행 가이드

### 환경 요구사항
- Windows 10/11 x64, Visual Studio 2022/2026 (MSVC C++20), Windows SDK, DirectX 11
- 컨트롤러(선택): Xbox 컨트롤러(XInput) 또는 PS4 DualShock 4(USB/Bluetooth Raw Input)

### 빌드 및 실행
1. 저장소 루트에서 솔루션 생성 스크립트를 실행하고 `GTLWeek15Team3.sln`을 엽니다.
2. **에디터(PIE) 실행:** Editor 타깃(`Debug x64` 또는 `Release x64`) 빌드 후 `GTLWeek15Team3Game` 프로젝트의 `Title` / `Field` / `BossArena` 맵을 열어 PIE 실행.
3. **패키징 게임 실행:** Game 타깃(`Release x64`) 빌드 후 실행. 테두리 없는 전체화면으로 진입하며 `Alt+Enter`로 창 모드를 전환할 수 있습니다.
4. **GAS 자동 회귀 검사:** `Tests/GAS/GASChecks.cpp` 기반 검사 실행 (`Scripts/RunGASChecks.ps1`, 최신 기준 **70 PASS / 0 FAIL / 0 SKIP**).

### 핵심 조작 요약 (키보드·마우스 / PS·Xbox 패드)
- **공통:** `Space`(`×`/`A`) 대시(Stamina 30), `R`(`□`/`X`) 회복약(최대 HP 30%, 3회), `Shift`(`R1`/`RB`) 달리기, `ESC`(`OPTIONS`/`Start`) 일시정지
- **Field · 해머(그라지):** 우클릭 이동(패드 좌스틱), `Q`(`△`/`Y`) 3연타, `W`(`R2`/`RT`) 3단계 차지(0.8s/1.6s, 슈퍼아머), `E`(`○`/`B`) 휠윈드 및 `Q` 마무리
- **BossArena · 태도(야도):** `WASD`(좌스틱) 이동, 좌클릭(`△`) 기본 연계, 우클릭(`○`) 찌르기, `MB4`(`R2`) 기인베기, `MB4+우클릭`(`R2+○`) 간파베기(34f), `MB4+Space`(`R2+×`) 특수 납도 → `MB4` 발도 패링(22f · 지연 6타), `Y`(`L2+△`) 날아차기→자동 내려찍기 6타, `0`(`R3`) 보스 락온

---

## 4. 핵심 서브시스템 설계 (본인 담당 영역)

### 4.1 경량 GAS (Gameplay Ability System)
- **소유권과 수명:** `APlayerState`가 `UAbilitySystemComponent`를 소유하고, `ATestCharacter`는 조종되는 Pawn 역할을 수행합니다. 씬 전환·재빙의 시 `Loadout` 스냅샷으로 장비·기인 색 유지 시간·쿨다운·사망 상태를 복원하되, 이전 월드의 진행 중 공격과 핸들은 폐기합니다.
- **단일 AttributeSet:** `UHunterAttributeSet`이 `UCharacterBaseAttributeSet`을 상속해 `Health`, `MaxHealth`, `Damage`, `Spirit`(0~100), `SpiritLevel`(0~3), `Stamina`(0~100)를 통합 관리합니다.
- **Gameplay Tag 기반 상태 기계:** `bool` 플래그 대신 `ActivationOwnedTags`(실행 중 기술·슈퍼아머), `GrantedTags`(패링 창 22f/34f, 회피 창 20f, 피격 경직 0.45s, 패링 성공 무적, 사망 무한 GE, 스태미나 회복 지연 1s), Loose Tag(`State.Hunter.HitProtectionDisabled` 보스방 전용)로 충돌 없는 상태 전이를 구성했습니다.
- **지연 참격 수명 분리:** 발도 패링 반격(155) 및 내려찍기(138)의 지연 6타를 별도 `GA_HunterAfterCuts`로 분리해, 다음 동작으로 연계해도 표적이 생존해 있으면 6타가 정상 적용되고 표적 사망/맵 이탈 시 안전하게 취소됩니다.

### 4.2 무기별 Anim Graph · 2D BlendSpace · GameplayCue 연출
- 태도와 해머 각각 독립된 Anim Graph와 Idle/Walk 2D BlendSpace를 구성해 스킬 진입·연계·복귀·피격·잡기·사망 포즈 전환을 블렌딩했습니다.
- 클립 사운드 키를 `Sound Notify → GA → GameplayCue` 경로로 통일해 Sound 에셋으로 재생하며, 155 발도 패링의 X자 검격은 `GameplayCue.Hunter.IaiCross` → `UHunterVfx`가 파티클 에셋 없이 `FParticleTrailBatch` 24점 대각선 리본으로 직접 생성합니다.

### 4.3 장치 독립 입력(XInput + DualShock 4 Raw Input) 및 보스 락온
- `Window.cpp` `PollGamepad`가 Xbox XInput(0~3 슬롯, 0.5초 주기 핫플러그 재탐색)과 DualShock 4 Raw Input HID(`WM_INPUT` `ParseDualShock4`)를 공통 `Core::FInput::Pad`로 정규화합니다.
- 포커스 복귀·연결 직후 중립 상태(`Armed`) 확인으로 오입력 방지, `Input.GetLastDevice()` / `Input.GetPadType()` Lua 노출로 HUD 아이콘 실시간 전환을 지원합니다.
- 보스전 락온(`ATestCharacter::UpdateLockOn`)은 `ABossArenaGameMode`에서만 활성화되며, 말레니아 최우선 선택 → 스프링암 yaw 보간(`min(1, 15*dt)`) → `AHUD::SetLockOnMarker`로 최상단(Z=`1<<20`) 흰 원 마커를 표시합니다.

### 4.4 패키징 게임 UX 및 점진 로딩·에셋 캐시 유지
- **시작 맵 점진 로딩(`FSceneLoadJob`):** 동기 `FSceneSerializer::Load`로 인한 검은 화면·응답 없음 문제를 워커 스레드 파싱 + 프레임당 25ms 점진 등록으로 전환하고, 창 숨김 상태로 전체화면 구성 후 `TitleMenu.masset` 배경을 먼저 그려 부드러운 진입을 구현했습니다.
- **씬 전환 에셋 캐시 유지 (`Engine.cpp`):** 패키징 게임 일반 씬 전환 시 `ReleaseLevelCaches()`가 Field 에셋 전체를 비우던 동작을 제거하고 이전 월드만 정리해 보스방↔Field 왕복 로딩 비용을 줄였습니다.

---

## 5. 검증 범위 및 알려진 한계

- **자동 회귀 검증:** `Tests/GAS/GASChecks.cpp` 기준 **70 PASS / 0 FAIL / 0 SKIP** (2026-12-07 실행) — 무기별 콤보·패링·지연 6타·말레니아 출혈 폭발 방어 통합·슈퍼아머·사망/부활·재빙의·게임패드·보스방 밖 락온 차단 포함.
- **빌드·로딩 확인:** Debug 게임 빌드에서 `FSceneLoadJob` 기반 시작 맵 점진 로드 성공(약 20초, Debug 기준).
- **별도 확인이 필요한 항목:**
  1. 보스방 내부에서 키보드 `0`번 락온 실전 동작(자동 테스트는 보스방 밖 차단만 검증)
  2. 씬 전환 에셋 캐시 유지 전후 실제 로딩 시간 감소량 및 메모리 증가량 정량 실측
  3. 시작 로딩 중 타이틀 화면 실제 렌더링 육안 확인
  4. Release 패키징 빌드 기준 전체 엔드투엔드 플레이 재확인
