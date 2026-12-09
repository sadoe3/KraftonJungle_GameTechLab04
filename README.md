<div align="center">

# KraftonJungle_GameTechLab04

**CHOI KANG IN · [`@sadoe3`](https://github.com/sadoe3)**  
크래프톤 정글 **Game Tech Lab 4기** · 게임 엔진 · 그래픽스 · 시스템 개발 포트폴리오 (`2026.09 ~ 2026.12`)

[![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](docs/Macaw_Engine_Architecture.md)
[![DirectX 11](https://img.shields.io/badge/DirectX%2011-107C10?style=flat-square&logo=xbox&logoColor=white)](week08/README.md)
[![HLSL](https://img.shields.io/badge/HLSL-Compute%20%26%20PostProcess-5C2D91?style=flat-square)](week07/README.md)
[![PhysX](https://img.shields.io/badge/NVIDIA%20PhysX-4.1%20%2F%205.9.1-76B900?style=flat-square&logo=nvidia&logoColor=white)](week14/README.md)
[![GAS](https://img.shields.io/badge/Unreal--Style%20GAS-Player%20Combat-0E1128?style=flat-square&logo=unrealengine&logoColor=white)](week15/README.md)
[![Archive Org](https://img.shields.io/badge/Hard%20Fork%20Archive-15%20Repos-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/KangIn-TechLab-Archive)

**15 Weeks · 15 Repositories · 450+ Author Commits · Custom 3D Engine → Action RPG `SOUL CARVER`**

[15주차 SOUL CARVER](week15/README.md) · [Macaw 최종 엔진 문서](docs/Macaw_Engine_Architecture.md) · [14주차 Terrain Physics](week14/README.md) · [13주차 PhysX·DoF](week13/README.md) · [12주차 Crash·Symbol](week12/README.md) · [Archive Org](https://github.com/KangIn-TechLab-Archive)

</div>

---

> [!NOTE]
> DirectX 11 게임 제작(1주차)에서 출발해 자체 3D 엔진·에디터의 코어, 렌더링 파이프라인, 에셋·애니메이션, 크래시 디버깅, 물리·지형, 그리고 **GAS 기반 액션 RPG 게임잼 「SOUL CARVER」**(15주차)까지 15주간 직접 구현한 기술 아카이브입니다.  
> 모든 주차 문서는 **팀 전체 구현과 개인 기여를 분리**하고, 개인 기여를 **`구현 목적 → 설계와 동작 → 해결한 문제`** 구조와 **실제 커밋·소스 코드 링크**로 정리했습니다.

---

## 대표 하이라이트

| 대표 프로젝트 | 핵심 구현 및 검증 성과 | 핵심 코드 (1-Click) |
| --- | --- | --- |
| **[15주차 · SOUL CARVER](week15/README.md)**<br><sub>Game Jam · GAS · 140 commits · **GAS 70/70 PASS**</sub> | UE GAS 경량 이식(`PlayerState` 소유 ASC), 태도(패링·지연 6타 수명 분리·X자 리본)·해머(3단계 차지·슈퍼아머·기절) 전투, 말레니아 출혈 통합, 무기별 Anim Graph, Xbox XInput + DS4 Raw Input HID, `FSceneLoadJob` 점진 로딩·씬 전환 에셋 캐시 유지 | [GA_HunterStance.cpp](https://github.com/tiresomenist/GTLWeek15Team3/blob/1b55492e/Source/Engine/Private/AbilitySystem/GA_HunterStance.cpp)<br>[HunterEffects.cpp](https://github.com/tiresomenist/GTLWeek15Team3/blob/1b55492e/Source/Engine/Private/AbilitySystem/HunterEffects.cpp)<br>[Window.cpp](https://github.com/tiresomenist/GTLWeek15Team3/blob/1b55492e/Source/Platform/Private/Window.cpp)<br>[GASChecks.cpp](https://github.com/tiresomenist/GTLWeek15Team3/blob/1b55492e/Tests/GAS/GASChecks.cpp) |
| **[14주차 · Terrain Physics](week14/README.md)**<br><sub>PhysX 5.9.1 · 30 commits · **회귀 265 · Lua 45 · NoCol 30 PASS**</sub> | Z-up Landscape ↔ Y-up `PxHeightField` 무오차 좌표 변환, `PxMeshQuery::getTriangle` 면 노멀 분리, 에디터 지형 피킹·LOD 표면 외곽선·`NoCollision` 전용 선택, 캐릭터 경사 보정, 60Hz 고정 스텝 차량 주행 | [LandscapeHeightfieldCollisionComponent.cpp](https://github.com/akghxhs55/Techlab4_Week14_Team3/blob/d34bbce/Source/Runtime/Landscape/LandscapeHeightfieldCollisionComponent.cpp)<br>[PhysScene.cpp](https://github.com/akghxhs55/Techlab4_Week14_Team3/blob/d34bbce/Source/Runtime/Physics/PhysScene.cpp) |
| **[13주차 · PhysX 4.1 & DoF](week13/README.md)**<br><sub>Physics + PostProcess · 27 commits</sub> | UE 4.27 책임 구조 기반 World별 `PxScene`·Component↔RigidBody 수명·Substep Tick·충돌 필터·CPU 파티클 쿼리 + Half-res Depth of Field(CoC 통합, 전경/배경 분리 Gather, 타일 범위 확장, Pre-Tonemap HDR 합성) | [WorldCollision.cpp](https://github.com/grukall/Week13_Team7/blob/fa89060/Source/Runtime/Collision/WorldCollision.cpp)<br>[DepthOfFieldGather.hlsl](https://github.com/grukall/Week13_Team7/blob/fa89060/Resources/Shader/DepthOfFieldGather.hlsl)<br>[DepthOfFieldDilate.hlsl](https://github.com/grukall/Week13_Team7/blob/fa89060/Resources/Shader/DepthOfFieldDilate.hlsl) |
| **[12주차 · Crash Dump & Symbol](week12/README.md)**<br><sub>Stability & Tooling · 16 commits</sub> | 외부 프로세스 `CrashDumpWriter`(Shared Memory + Event IPC), SEH+CRT/C++ 런타임 수집, PDB Git Source Indexing(`SrcSrv`)·SymStore 게시·`SlnGenerator` 도구 자동화, `.dmp` 드롭 VS 분석 런처 | [WindowsCrashReporting.cpp](https://github.com/sadoe3/TechLab_Week12_Team1/blob/822ee3e/Source/Runtime/Core/Windows/WindowsCrashReporting.cpp)<br>[CrashDumpWriter/Main.cpp](https://github.com/sadoe3/TechLab_Week12_Team1/blob/822ee3e/Source/Programs/CrashDumpWriter/Main.cpp)<br>[StageSymbols.ps1](https://github.com/sadoe3/TechLab_Week12_Team1/blob/822ee3e/Setup/StageSymbols.ps1) |

---

## 15주 엔진 진화 로드맵

```mermaid
flowchart LR
    W1["Week 01<br/>DX11 Game<br/>The Last Circle"]
    W24["Week 02–04<br/>Engine Core & Editor<br/>Serialize · Undo · AABB · Multi-Viewport"]
    W58["Week 05–08<br/>Rendering & Optimization<br/>Profiler · BVH LOD · Fog · FXAA<br/>Tile Light Culling · Shadow · CSM"]
    W911["Week 09–11<br/>Gameplay · Asset · Anim<br/>CameraManager · SpringArm<br/>FBX Importer · AnimGraph · Notify"]
    W1214["Week 12–14<br/>Stability & Physics<br/>Crash Dump · Symbol Server<br/>PhysX 4.1 · DoF · Terrain Physics"]
    W15["Week 15<br/>Game Jam: SOUL CARVER<br/>GAS · Combat · AnimGraph<br/>XInput/DS4 · Packaging UX"]

    W1 --> W24 --> W58 --> W911 --> W1214 --> W15

    style W1 fill:#1f2937,stroke:#6b7280,color:#f9fafb
    style W24 fill:#1e3a5f,stroke:#3b82f6,color:#f9fafb
    style W58 fill:#312e81,stroke:#818cf8,color:#f9fafb
    style W911 fill:#14532d,stroke:#22c55e,color:#f9fafb
    style W1214 fill:#7c2d12,stroke:#f97316,color:#f9fafb
    style W15 fill:#7f1d1d,stroke:#ef4444,color:#f9fafb
```

---

## 분야별 주요 기여

| 분야 | 직접 구현·개선한 내용 | 상세 기록 |
| --- | --- | --- |
| **엔진 코어·편집 도구** | `UObject` 직렬화·`FUndoSystem`, AABB 레이캐스팅 피킹·화면 정렬 카메라 기즈모, 다중 뷰포트·`.ini` 레이아웃 저장, UE식 `APlayerCameraManager`·`USpringArmComponent`·카메라 랙/충돌 프로브 | [W02](week02/README.md) · [W03](week03/README.md) · [W04](week04/README.md) · [W09](week09/README.md) |
| **렌더링·최적화** | 루프 프로파일러·로컬 Octree·BVH 기반 LOD·Tickable List, Scene Depth·Exponential Height Fog·FXAA, Compute Shader 기반 Tile-Based Light Culling, Spot/Point/Directional Shadow Mapping 및 Directional CSM, Half-res Depth of Field(DoF) | [W05](week05/README.md) · [W06](week06/README.md) · [W07](week07/README.md) · [W08](week08/README.md) · [W13](week13/README.md) |
| **에셋·애니메이션** | FBX SDK 스켈레톤·바인드 포즈·스킨 웨이트·임베디드 텍스처 바이너리 에셋(v3) 파이프라인, Bone별 가중 포즈 블렌딩·`BlendSpace1D`·Anim Graph·`AnimNotify`/`AnimNotifyState`·Lua 콜백 연동 | [W10](week10/README.md) · [W11](week11/README.md) |
| **안정성·물리·지형** | 외부 프로세스 MiniDump 수집(SEH+CRT)·PDB Git Source Indexing·SymStore·VS 디버거 런처 자동화, PhysX 4.1 공용 Physics Interface, PhysX 5.9.1 Heightfield 지형 충돌·에디터 피킹/외곽선·캐릭터 경사·60Hz 고정 스텝 차량 | [W12](week12/README.md) · [W13](week13/README.md) · [W14](week14/README.md) |
| **게임플레이·게임잼** | DirectX 생존 게임 `The Last Circle`, Macaw 엔진 기반 액션 RPG `SOUL CARVER` — 경량 GAS·태도/해머 전투·말레니아 출혈 통합·무기별 Anim Graph·Xbox/DS4 게임패드·보스전 락온·점진 로더/에셋 캐시 유지 | [W01](week01/README.md) · [W15](week15/README.md) |

---

## 주차별 목차 (Week 01 – Week 15)

> 각 주차를 클릭하면 **프로젝트 요약 · 본인 기여(`구현 목적 → 설계와 동작 → 해결한 문제`) · 고정 커밋 근거**를 확인할 수 있습니다. 🔒 표시는 비공개 원본입니다.

| 주차 | 프로젝트 / 주제 | 핵심 담당 구현 | 본인 커밋 | 원본 / Archive |
| :---: | --- | --- | :---: | --- |
| **[01](week01/README.md)** | The Last Circle | DirectX 11 Renderer · 투사체 스킬 계층 | Archive | [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive/Week01_TheLastCircle) |
| **[02](week02/README.md)** | Macaw Engine 기초 | `UObject` 직렬화 · `FUndoSystem` · GUID Map | 27 | [wewe231223](https://github.com/wewe231223/Macaw) · [Archive](https://github.com/KangIn-TechLab-Archive/Week02_Macaw) |
| **[03](week03/README.md)** | Engine 구조 · Rendering | AABB 피킹 · 화면 정렬 카메라 기즈모 · `FName` 직렬화 | 24 | [dlrudgh07](https://github.com/dlrudgh07/JungleTechLab_Week3) · [Archive](https://github.com/KangIn-TechLab-Archive/Week03_JungleTechLab_Week3) |
| **[04](week04/README.md)** | Multiple Viewports · Frustum | 다중 뷰포트 · Orthographic 드래그 · `.ini` 레이아웃 | 20 | [Seokwon-Park](https://github.com/Seokwon-Park/Techlab4_Week04_Team4) 🔒 |
| **[05](week05/README.md)** | Profiler · Culling · LOD | 루프 프로파일러 · 로컬 Octree · BVH LOD · Tickable List | 16 | [rurain7763](https://github.com/rurain7763/WEEK5TEAM7) · [Archive](https://github.com/KangIn-TechLab-Archive/Week05_WEEK5TEAM7) |
| **[06](week06/README.md)** | PIE · Fog · FXAA | Scene Depth · Exponential Height Fog · FXAA | 10 | [Kimyoungkyun-jg](https://github.com/Kimyoungkyun-jg/week6_team5) · [Archive](https://github.com/KangIn-TechLab-Archive/Week06_week6_team5) |
| **[07](week07/README.md)** | Tile-Based Light Culling | Compute Shader · Depth Pre-Pass · Light Grid Debug | 31 | [sadoe3](https://github.com/sadoe3/TechLabWeek7Team4) · [Archive](https://github.com/KangIn-TechLab-Archive/Week07_TechLabWeek7Team4) |
| **[08](week08/README.md)** | Shadow Mapping · CSM | Spot/Point/Dir Shadow Depth · Directional CSM | 20 | [Y0ngjun](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9) · [Archive](https://github.com/KangIn-TechLab-Archive/Week08_GTL4_WEEK8_TEAM9) |
| **[09](week09/README.md)** | Collision · Camera Manager | `APlayerCameraManager` · `USpringArmComponent` · Substep Lag | 43 | [sadoe3](https://github.com/sadoe3/TechLab_Week9_Team8) · [Archive](https://github.com/KangIn-TechLab-Archive/Week09_TechLab_Week9_Team8) |
| **[10](week10/README.md)** | FBX Importer | FBX SDK 스켈레탈 메시 · 바이너리 베이크(v3) · `DeepConvertScene` | 13 | [Seokwon-Park](https://github.com/Seokwon-Park/Techlab4_Week10_Team3) · [Archive](https://github.com/KangIn-TechLab-Archive/Week10_Techlab4_Week10_Team3) |
| **[11](week11/README.md)** | Anim Graph · Blending · Notify | `BlendSpace1D` · Anim Graph · `AnimNotifyState` · Lua 콜백 | 33 | [ppika-chu](https://github.com/ppika-chu/week11_team6) · [Archive](https://github.com/KangIn-TechLab-Archive/Week11_week11_team6) |
| **[12](week12/README.md)** | Crash Dump · PDB · Symbol | 외부 Writer(IPC) · PDB Git Source Indexing · SymStore · VS 런처 | 16 | [sadoe3](https://github.com/sadoe3/TechLab_Week12_Team1) · [Archive](https://github.com/KangIn-TechLab-Archive/Week12_TechLab_Week12_Team1) |
| **[13](week13/README.md)** | PhysX 4.1 · Depth of Field | 공용 Physics Interface · Half-res DoF(CoC · Gather · Tile Dilate) | 27 | [grukall](https://github.com/grukall/Week13_Team7) · [Archive](https://github.com/KangIn-TechLab-Archive/Week13_Week13_Team7) |
| **[14](week14/README.md)** | Terrain Physics | PhysX 5.9.1 Heightfield · 에디터 피킹/외곽선 · 60Hz 차량 | 30 | [akghxhs55](https://github.com/akghxhs55/Techlab4_Week14_Team3) · [Archive](https://github.com/KangIn-TechLab-Archive/Week14_Techlab4_Week14_Team3) |
| **[15](week15/README.md)** | **SOUL CARVER (게임잼)** | **GAS · 태도/해머 전투 · AnimGraph · 패드/락온 · 점진 로딩** | **140** | [tiresomenist](https://github.com/tiresomenist/GTLWeek15Team3) · [Archive](https://github.com/KangIn-TechLab-Archive/Week15_GTLWeek15Team3) |

---

## 기술 문서 & 아카이브 운영

- **[Macaw 최종 엔진 아키텍처 문서](docs/Macaw_Engine_Architecture.md)** — 모듈 계층도, 입력→전투→렌더 시퀀스 다이어그램, 빌드·조작 가이드, 핵심 서브시스템 설계 및 검증 범위
- **[Repository 관리 & Hard Forking 전략](docs/Repository_Management_Guide.md)** — `KangIn-TechLab-Archive` Hard Fork 절차, 브랜치 정리, `v1.0-weekXX-archive` 태그 규칙
- **[원본 메타데이터 (`sources.json`)](sources.json)** — 15개 주차 원본·Archive URL, 공개 범위, 고정 참조 커밋 SHA

<details>
<summary><b>원본과 기여를 읽는 방법 (클릭해서 펼치기)</b></summary>

- 이 저장소는 주차별 기술 문서와 원본 커밋 근거를 모은 **공개 포트폴리오 인덱스**입니다. 팀 전체 소스코드와 대용량 바이너리 에셋은 복제하지 않았습니다.
- 15개 주차의 독립 보존용 Hard Fork는 [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive) Organization에 보관하며, 각 주차 최종 커밋에 `v1.0-weekXX-archive` 태그를 부여했습니다.
- **4주차**는 팀 원본이 비공개이므로 `🔒 비공개`로 표기하고 코드·에셋을 노출하지 않았습니다.
- 각 주차 문서의 **내 기여**는 `CHOI KANG IN` (`sadoe3`) 작성 커밋의 실제 변경 이력을 대조해 작성했으며, 팀원 구현 범위와 명확히 구분했습니다.
- **기록 기준일:** `2026-12-09`

</details>
