[전체 목차](../README.md) · [← 3주차](../week03/README.md) · [5주차 →](../week05/README.md)

# 4주차 · Multiple Viewports · View Frustum

![Week 04](https://img.shields.io/badge/Week-04-1e3a5f?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-Multi--Viewport%20%C2%B7%20Frustum-00599C?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-20-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Private%20%F0%9F%94%92-6e7681?style=flat-square)

> [!NOTE]
> 단일 뷰포트 엔진을 다중 뷰포트(Perspective + Top/Front/Side Orthographic)와 스플리터 구조로 확장하고 View Frustum을 적용한 4주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Seokwon-Park/Techlab4_Week04_Team4](https://github.com/Seokwon-Park/Techlab4_Week04_Team4) 🔒 | 비공개 | `main` (`5da3fb5`) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week04_Techlab4_Week04_Team4](https://github.com/KangIn-TechLab-Archive/Week04_Techlab4_Week04_Team4) 🔒 *(비공개 원본으로 접근 권한이 필요하며, 이 공개 목차에는 과제 코드·에셋을 복사하지 않았습니다.)*

## 핵심 내용

- 1분할·4분할 등 다중 뷰포트 및 스플리터(Splitter) 레이아웃 구성
- Perspective / Orthographic 카메라 투영과 View Frustum 처리
- 뷰포트별 입력 포커스, 그리드, 기즈모 및 선택 액터 하이라이트

## 내 기여

**다중 뷰포트 핵심 구조 구현**, **Orthographic 뷰포트 조작·드래그**, **레이아웃 `.ini` 영속화**, **스플리터·그리드·Near Plane·하이라이트 버그 수정**을 담당했습니다.

### 1. Multiple Viewports 아키텍처 구현 및 `.ini` 레이아웃 저장

- **구현 목적:** 여러 뷰포트가 독립적인 카메라·투영 행렬·영역을 가지면서도 동일한 월드를 렌더링하고, 에디터 재실행 시 사용자가 설정한 분할 레이아웃을 유지하도록 했습니다.
- **설계와 동작:** 다중 뷰포트 렌더링 루프와 활성 뷰포트 선택 메커니즘을 구현·리팩토링하고, 현재 뷰포트 레이아웃 타입을 `.ini` 설정 파일에 저장·복원하도록 연결했습니다.
- **해결한 문제:** 활성 뷰포트 전환이 입력 위치와 어긋나던 문제와 스플리터 경계 드래그 시 발생하는 레이아웃 버그를 수정했습니다.
- 근거: `ce5d52c` (다중 뷰포트 구현) · `1eba62f` (`.ini` 레이아웃 저장) · `e85551c` (뷰포트 리팩토링) · `4906bc8` (활성 뷰 선택 방식 개선) · `f62a625` (스플리터 버그 수정)

### 2. Orthographic 뷰포트 드래그 이동 및 렌더링 안정화

- **구현 목적:** 정투영(Orthographic) 뷰포트에서 씬을 자유롭게 패닝(Pan)하고, 줌·스케일 극단값에서도 화면이 깨지지 않도록 했습니다.
- **설계와 동작:** Orthographic 뷰포트 드래그 이동 기능을 추가하고, Orthographic Width 상한 초과 시 투영이 무너지는 문제를 클램핑으로 방지했습니다.
- **해결한 문제:** Near Plane 클리핑 오류, 미세 스케일링(tiny scaling) 시 변환 오류, UUID 회전·그리드 렌더링·선택 액터 하이라이트·텍스처 렌더링 버그를 수정했습니다.
- 근거: `af0c654` (Orthographic 드래그 이동) · `5d6f22f` (Orthographic width 오버플로우 수정) · `b692239` (Near plane 수정) · `71afff3` (선택 액터 하이라이트 수정) · `5da3fb5` (미세 스케일링 이슈 수정)
