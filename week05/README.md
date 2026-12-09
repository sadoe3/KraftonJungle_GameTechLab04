[전체 목차](../README.md) · [← 4주차](../week04/README.md) · [6주차 →](../week06/README.md)

# 5주차 · Profiler · Culling · Spatial Partitioning · LOD

![Week 05](https://img.shields.io/badge/Week-05-312e81?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-Profiler%20%C2%B7%20Octree%20%C2%B7%20BVH%20LOD-5C2D91?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-16-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 대규모 씬에서 프레임 병목을 측정하고, 공간 분할(Octree·BVH)·Frustum Culling·LOD·Tick 최적화를 적용한 5주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [rurain7763/WEEK5TEAM7](https://github.com/rurain7763/WEEK5TEAM7) | 공개 | [8f38604](https://github.com/rurain7763/WEEK5TEAM7/tree/8f38604b9e17f9acb172977ffdc04c1f9b47ad64) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week05_WEEK5TEAM7](https://github.com/KangIn-TechLab-Archive/Week05_WEEK5TEAM7)

## 핵심 내용

- CPU/렌더 프레임 프로파일러를 통한 병목 측정
- Frustum Culling, 공간 분할(Octree / BVH), 거리 기반 LOD
- 렌더 파이프라인 바인딩 및 Tick 순회 최적화

## 내 기여

**엔진 루프 프로파일러 연동**, **이식 가능한 로컬 Octree**, **BVH 기반 LOD 계산·순회**, **Tickable List 및 파이프라인/스마트포인터 최적화**를 담당했습니다.

### 1. 엔진 루프 프로파일러 및 Tickable List 최적화

- **구현 목적:** 추측이 아닌 실측 데이터를 기반으로 병목 구간을 찾고, 매 프레임 모든 액터를 불필요하게 순회하는 CPU 비용을 줄이고자 했습니다.
- **설계와 동작:** 엔진 메인 루프에 프로파일러 계측 코드를 심어 구간별 소요 시간을 측정하고, 실제 Tick이 필요한 객체만 별도 리스트(`Tickable List`)로 관리해 순회 대상을 축소했습니다.
- **해결한 문제:** 대량 정적 오브젝트가 배치된 씬에서 매 프레임 발생하던 Tick 오버헤드와 UUID 처리 비용, 불필요한 파이프라인 재바인딩 및 `shared_ptr` 복사 오버헤드를 줄였습니다.
- 근거: [프로파일러 루프 추가](https://github.com/rurain7763/WEEK5TEAM7/commit/d62664b) · [Tickable List 구현](https://github.com/rurain7763/WEEK5TEAM7/commit/9771031) · [Tickable·UUID 최적화](https://github.com/rurain7763/WEEK5TEAM7/commit/44f1b24) · [파이프라인 바인딩·shared_ptr 최적화](https://github.com/rurain7763/WEEK5TEAM7/commit/1877981)

### 2. 로컬 Octree 및 BVH 기반 LOD 통합

- **구현 목적:** 공간 분할 트리 순회와 거리 기반 LOD 선택을 연결해 원거리 메시의 정점·드로우 비용을 낮추고자 했습니다.
- **설계와 동작:** 다른 엔진에도 쉽게 이식할 수 있는 독립 로컬 Octree를 구현한 뒤, 팀 통합 방향에 맞춰 BVH 순회(traversal) 단계에서 LOD를 계산하고 `Tick()`에서 LOD 전환을 처리하도록 통합했습니다.
- **해결한 문제:** 시연 직전 카메라 로드 오류와 오브젝트 리스트 복원 이슈를 수정해 씬 로딩 일관성을 확보했습니다.
- 근거: [로컬 Octree 구현](https://github.com/rurain7763/WEEK5TEAM7/commit/f88731f) · [BVH 기반 LOD 구현](https://github.com/rurain7763/WEEK5TEAM7/commit/79ada45) · [BVH traversal LOD 계산](https://github.com/rurain7763/WEEK5TEAM7/commit/0507505) · [Tick 기반 LOD 처리](https://github.com/rurain7763/WEEK5TEAM7/commit/efcd127)
