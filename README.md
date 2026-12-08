# KraftonJungle_GameTechLab04

**CHOI KANG IN · [sadoe3](https://github.com/sadoe3)**

크래프톤 정글 **Game Tech Lab 4기 · 게임 엔진·그래픽스·시스템 개발 포트폴리오**

**1~15주차 · 주차별 문서 15개 · 원본 저장소 15개 · Hard Fork Archive: [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive)**

DirectX 11 기반 게임 제작에서 출발해 자체 3D 게임 엔진(Macaw 등)의 코어, 렌더링 파이프라인, 에셋·애니메이션, 크래시 디버깅, 물리·지형, GAS 기반 액션 RPG 게임잼(`SOUL CARVER`)까지 15주간 구현한 기록입니다. 각 주차 문서에서는 **팀 전체 구현과 개인 기여를 분리**하고, 개인 기여를 **구현 목적 → 설계와 동작 → 해결한 문제** 구조와 실제 커밋 링크 근거로 정리했습니다.

[15주차 SOUL CARVER](week15/README.md) · [최종 엔진 아키텍처 문서](docs/Macaw_Engine_Architecture.md) · [14주차 Terrain Physics](week14/README.md) · [13주차 PhysX·DoF](week13/README.md) · [12주차 Crash Dump·Symbol](week12/README.md)

## 주요 기여 한눈에 보기

| 분야 | 직접 구현·개선한 내용 | 상세 기록 |
| --- | --- | --- |
| **엔진 코어·편집 도구** | `UObject` 직렬화·`FUndoSystem`, AABB 레이캐스팅 피킹·화면 정렬 카메라 기즈모, 다중 뷰포트·`.ini` 레이아웃 저장, UE식 `APlayerCameraManager`·`USpringArmComponent`·카메라 랙/충돌 프로브 | [2주차](week02/README.md) · [3주차](week03/README.md) · [4주차](week04/README.md) · [9주차](week09/README.md) |
| **렌더링·최적화** | 루프 프로파일러·로컬 Octree·BVH 기반 LOD·Tickable List, Scene Depth·Exponential Height Fog·FXAA, Compute Shader 기반 Tile-Based Light Culling, Spot/Point/Directional Shadow Mapping 및 Directional CSM, Half-res Depth of Field(DoF) | [5주차](week05/README.md) · [6주차](week06/README.md) · [7주차](week07/README.md) · [8주차](week08/README.md) · [13주차](week13/README.md) |
| **에셋·애니메이션** | FBX SDK 스켈레톤·바인드 포즈·스킨 웨이트·임베디드 텍스처 바이너리 에셋 파이프라인, Bone별 가중 포즈 블렌딩·`BlendSpace1D`·Anim Graph·`AnimNotify`/`AnimNotifyState`·Lua 콜백 연동 | [10주차](week10/README.md) · [11주차](week11/README.md) |
| **안정성·물리·지형** | 외부 프로세스 MiniDump 수집(SEH+CRT)·PDB Git Source Indexing·SymStore·VS 디버거 런처 자동화, PhysX 4.1 공용 Physics Interface, PhysX 5.9.1 Heightfield 지형 충돌·에디터 피킹/외곽선·캐릭터 경사·60Hz 고정 스텝 차량 | [12주차](week12/README.md) · [13주차](week13/README.md) · [14주차](week14/README.md) |
| **게임플레이·게임잼** | DirectX 생존 게임 `The Last Circle`, Macaw 엔진 기반 액션 RPG `SOUL CARVER` — 경량 GAS·태도/해머 전투·말레니아 출혈 통합·무기별 Anim Graph·Xbox/DS4 게임패드·보스전 락온·점진 로더/에셋 캐시 유지 | [1주차](week01/README.md) · [15주차](week15/README.md) |

## 주차별 목차

주차를 누르면 프로젝트 요약, 본인 기여(`구현 목적 → 설계와 동작 → 해결한 문제`), 커밋 근거를 볼 수 있습니다. 🔒 표시는 비공개 원본입니다.

| 주차 | 학습·프로젝트 | 핵심 담당 주제 | 원본 저장소 |
| --- | --- | --- | --- |
| [1주차](week01/README.md) | The Last Circle | DirectX 게임 · Renderer · Skills | [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive/Week01_TheLastCircle) |
| [2주차](week02/README.md) | Macaw Engine 기초 | UObject 직렬화 · `FUndoSystem` | [wewe231223](https://github.com/wewe231223/Macaw) |
| [3주차](week03/README.md) | Engine 구조 · Rendering | AABB 피킹 · 카메라 기즈모 · 직렬화 | [dlrudgh07](https://github.com/dlrudgh07/JungleTechLab_Week3) |
| [4주차](week04/README.md) | Multiple Viewports · Frustum | 다중 뷰포트 · Orthographic 드래그 · 레이아웃 | [Seokwon-Park](https://github.com/Seokwon-Park/Techlab4_Week04_Team4) 🔒 |
| [5주차](week05/README.md) | Profiler · Culling · LOD | 프로파일러 · Octree · BVH LOD · Tick 최적화 | [rurain7763](https://github.com/rurain7763/WEEK5TEAM7) |
| [6주차](week06/README.md) | PIE · Fog · FXAA | Scene Depth · Height Fog · FXAA | [Kimyoungkyun-jg](https://github.com/Kimyoungkyun-jg/week6_team5) |
| [7주차](week07/README.md) | Tile-Based Light Culling | Compute Shader · Depth Pre-Pass · Light Grid | [sadoe3](https://github.com/sadoe3/TechLabWeek7Team4) |
| [8주차](week08/README.md) | Shadow Mapping · CSM | Shadow Depth Pass · Directional CSM | [Y0ngjun](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9) |
| [9주차](week09/README.md) | Collision · Camera Manager | `APlayerCameraManager` · `USpringArmComponent` | [sadoe3](https://github.com/sadoe3/TechLab_Week9_Team8) |
| [10주차](week10/README.md) | FBX Importer | FBX SDK 스켈레탈 메시 · 바이너리 베이크 | [Seokwon-Park](https://github.com/Seokwon-Park/Techlab4_Week10_Team3) |
| [11주차](week11/README.md) | Anim Graph · Blending · Notify | `BlendSpace1D` · Anim Graph · Notify/Lua | [ppika-chu](https://github.com/ppika-chu/week11_team6) |
| [12주차](week12/README.md) | Crash Dump · PDB · Symbol | 외부 Writer · Git Source Indexing · SymStore | [sadoe3](https://github.com/sadoe3/TechLab_Week12_Team1) |
| [13주차](week13/README.md) | PhysX 4.1 · DoF | 공용 Physics Interface · Half-res Depth of Field | [grukall](https://github.com/grukall/Week13_Team7) |
| [14주차](week14/README.md) | Terrain Physics | PhysX 5.9.1 Heightfield · 피킹/외곽선 · 주행 | [akghxhs55](https://github.com/akghxhs55/Techlab4_Week14_Team3) |
| [15주차](week15/README.md) | SOUL CARVER (게임잼) | GAS · 태도/해머 전투 · 패드/락온 · 패키징 UX | [tiresomenist](https://github.com/tiresomenist/GTLWeek15Team3) |

## 기술별 바로가기

- **엔진 코어·에디터**: [2주차 직렬화·Undo](week02/README.md), [3주차 AABB 피킹·기즈모](week03/README.md), [4주차 다중 뷰포트](week04/README.md), [9주차 카메라 매니저·SpringArm](week09/README.md)
- **렌더링·최적화**: [5주차 프로파일러·BVH LOD](week05/README.md), [6주차 Fog·FXAA](week06/README.md), [7주차 Tile Light Culling](week07/README.md), [8주차 Shadow·CSM](week08/README.md), [13주차 Depth of Field](week13/README.md)
- **에셋·애니메이션**: [10주차 FBX Importer](week10/README.md), [11주차 Anim Graph·Blending·Notify](week11/README.md)
- **안정성·물리·지형**: [12주차 Crash Dump·Symbol Server](week12/README.md), [13주차 PhysX 4.1](week13/README.md), [14주차 Terrain Physics](week14/README.md)
- **게임 제작·GAS**: [1주차 The Last Circle](week01/README.md), [15주차 SOUL CARVER](week15/README.md), [Macaw 최종 엔진 문서](docs/Macaw_Engine_Architecture.md)

## 원본과 기여를 읽는 방법

- 이 저장소는 주차별 문서와 원본 커밋 근거를 모은 공개 포트폴리오 인덱스입니다. 팀 원본 코드와 대용량 에셋은 복사하지 않았습니다.
- 각 주차의 독립 보존용 Hard Fork는 [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive) Organization에 관리합니다. 비공개 원본(4주차 🔒)은 접근 권한이 필요합니다.
- 각 문서의 **내 기여**는 작성자(`CHOI KANG IN` / `sadoe3`)의 실제 커밋 이력을 바탕으로 정리했으며, 팀원 구현 범위와 구분해 기록했습니다.
- 원본별 참조 브랜치와 고정 커밋 SHA는 [sources.json](sources.json)에서 확인할 수 있습니다.

## 기록 기준

**2026-12-09** 기준으로 1~15주차 원본 저장소와 본인 작성 커밋, 학습 아카이브를 대조해 작성했습니다.
