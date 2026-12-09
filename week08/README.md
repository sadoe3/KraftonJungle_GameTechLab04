[전체 목차](../README.md) · [← 7주차](../week07/README.md) · [9주차 →](../week09/README.md)

# 8주차 · Shadow Mapping · Directional CSM

![Week 08](https://img.shields.io/badge/Week-08-312e81?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-Shadow%20Mapping%20%C2%B7%20CSM-5C2D91?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-20-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 광원별 Shadow Mapping(Spot·Point·Directional)과 원거리·근거리 그림자 해상도 균형을 위한 Directional Cascaded Shadow Maps(CSM)를 구현한 8주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Y0ngjun/GTL4_WEEK8_TEAM9](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9) | 공개 | [9934217](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/tree/9934217e9b1035296d406d54785b3bddcecde62c) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week08_GTL4_WEEK8_TEAM9](https://github.com/KangIn-TechLab-Archive/Week08_GTL4_WEEK8_TEAM9)

## 핵심 내용

- Depth-Prepass 기반 Tile Light Culling 이식 및 뷰포트 렌더링 소유권 정리
- Spot / Directional / Point(Cubemap) Shadow Depth Pass와 Shadow Map 프리뷰
- Directional CSM(UE 분할 방식, Cascade 선택·샘플링, 경계 블렌딩, 디버그 시각화)
- *(팀원 구현)* Shadow Atlas, PCF/PCSS, Shadow Caching

## 내 기여

**공통 Shadow Mapping 파이프라인(Spot·Directional·Point)**과 **Directional CSM 분할·선택·경계 블렌딩·시각 디버깅**, 그리고 **뷰포트/텍스처 배열 기반 리팩토링**을 담당했습니다.

### 1. DSV 전용 렌더 패스 및 Spot·Directional·Point Shadow Mapping

- **구현 목적:** 광원 타입별로 깊이 맵을 생성하고 조명 파이프라인에 그림자 조회 데이터와 Cast/Receive 설정을 일관되게 연결하고자 했습니다.
- **설계와 동작:** 2D Texture Array 및 Cubemap Array 텍스처 타입을 추가하고, `FRenderingDesc`가 컬러 타깃 없이 DSV 전용 출력(Depth-only pass)을 지원하도록 리팩토링했습니다. 이어 Spot·Directional·Point Shadow Depth Pass와 에디터용 Shadow Map 프리뷰를 구현했습니다.
- 근거: [Texture Array·Cubemap 추가](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/ab2c842) · [DSV 전용 FRenderingDesc](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/3ea692a) · [Shadow Depth Pass](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/ae78b8e) · [Spot/Directional/Point 그림자](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/8e92c2c) · [Shadow Map 프리뷰](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/d08eef1)

### 2. Directional CSM 분할·경계 블렌딩 및 디버그 시각화

- **구현 목적:** 단일 Directional Shadow Map의 원거리 앨리어싱·근거리 해상도 부족을 해결하고, Cascade 전환 경계에서 그림자 해상도가 급변하는 이질감을 완화하고자 했습니다.
- **설계와 동작:** Directional Shadow 소유권을 뷰포트 단위로 이동한 뒤, Cascade별 깊이 생성·프리뷰, 셰이더의 Cascade 선택·샘플링, UE 방식의 Split 분할 공식 적용, 그리고 전환 대역(Transition Band) 경계 블렌딩을 구현했습니다.
- **해결한 문제:** Cascade 영역이 눈으로 확인되지 않아 디버깅이 어렵던 문제를 해결하기 위해 Cascade별 색상 오버레이 디버깅 모드와 전용 시연 씬을 추가했습니다.
- 근거: [CSM 깊이 생성·프리뷰](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/e32dcbd) · [CSM 선택·샘플링 통합](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/d1a6907) · [Cascade 경계 블렌딩](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/08a540b) · [UE Split 방식 적용](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/1b34398) · [CSM 시각 디버깅](https://github.com/Y0ngjun/GTL4_WEEK8_TEAM9/commit/417d49b)
