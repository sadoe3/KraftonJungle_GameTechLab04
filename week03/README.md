[전체 목차](../README.md) · [← 2주차](../week02/README.md) · [4주차 →](../week04/README.md)

# 3주차 · Engine 구조 · Rendering Process

![Week 03](https://img.shields.io/badge/Week-03-1e3a5f?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-AABB%20Picking%20%C2%B7%20Gizmo%20%C2%B7%20Serialize-00599C?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-24-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 기존 엔진 구조를 분석하고, 렌더링 파이프라인 정리·오브젝트 피킹·씬 직렬화·에디터 편의 기능을 확장한 3주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [dlrudgh07/JungleTechLab_Week3](https://github.com/dlrudgh07/JungleTechLab_Week3) | 공개 | [42fdf66](https://github.com/dlrudgh07/JungleTechLab_Week3/tree/42fdf66fd5e5b38ab469c952f54562ffa088948f) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week03_JungleTechLab_Week3](https://github.com/KangIn-TechLab-Archive/Week03_JungleTechLab_Week3)

## 핵심 내용

- 3D 엔진 아키텍처 정리 및 DirectX 11 렌더링 프로세스 분석
- Ray-AABB 기반 오브젝트 피킹, 선택 하이라이트, 화면 정렬 카메라 기즈모
- 씬 파일 탐색기 로드, `FName` 포함 직렬화 복구, 텍스처 로딩 및 파티클 컴포넌트

## 내 기여

**AABB 기반 레이캐스팅 피킹**, **화면 정렬 카메라 회전 기즈모**, **씬 파일 탐색기 및 직렬화 안정화**, **렌더링/머티리얼·파티클 개선**을 담당했습니다.

### 1. AABB 기반 레이캐스팅 피킹 및 선택 하이라이트

- **구현 목적:** 마우스 클릭으로 3D 씬의 오브젝트를 정확하고 빠르게 선택하고 시각적으로 강조하기 위해 피킹 경로를 재구성했습니다.
- **설계와 동작:** 프리미티브 컴포넌트별 AABB를 계산해 레이-AABB 교차 검사로 피킹을 리팩토링하고, `PrimitiveComponent`의 색상 변경·하이라이트 드로우 경로를 정리했습니다.
- **해결한 문제:** 피킹 오작동과 클래스 정보 누락, 선택 하이라이트 렌더링 깨짐 이슈를 해결했습니다.
- 근거: [AABB 레이캐스팅 피킹](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/9178903) · [피킹·클래스 정보 수정](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/842507d) · [하이라이트 드로우 수정](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/fb9aaba) · [PrimitiveComponent 색상 리팩토링](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/cfd7700)

### 2. 화면 정렬 카메라 회전 기즈모 및 씬 파일 탐색기

- **구현 목적:** 에디터 뷰포트에서 현재 카메라의 회전 방향을 직관적으로 파악하고, 씬 파일을 경로 입력 없이 열 수 있도록 UX를 개선했습니다.
- **설계와 동작:** 화면 정렬(Screen-aligned) 렌더링을 활용해 카메라 회전 기즈모를 구현하고, 씬 로딩에 파일 탐색기 다이얼로그를 연결했습니다.
- **해결한 문제:** 기본 머티리얼 누락, Unlit 플래그 잔류, 릴리스 빌드 오류를 정리하고 텍스처 로딩·빗방울 파티클 컴포넌트를 추가했습니다.
- 근거: [카메라 회전 기즈모](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/5e582ad) · [씬 로딩 파일 탐색기](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/e7721a6) · [텍스처 로딩·렌더링 수정](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/4b9aa6b) · [빗방울 파티클 컴포넌트](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/f59fb33)

### 3. `FName` 직렬화 및 씬 직렬화 가이드·복구

- **구현 목적:** 팀원들이 새 컴포넌트를 추가할 때 직렬화가 깨지지 않도록 기준을 세우고 누락 필드를 복구했습니다.
- **설계와 동작:** `UObject` 직렬화에 `FName` 항목을 추가하고, 특수 컴포넌트 직렬화 버그를 수정하며 직렬화 가이드를 문서화했습니다.
- 근거: [직렬화 복구](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/904b36d) · [FName 직렬화 추가](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/e23af37) · [직렬화 가이드](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/9aeede8) · [직렬화 수정](https://github.com/dlrudgh07/JungleTechLab_Week3/commit/87b65a8)
