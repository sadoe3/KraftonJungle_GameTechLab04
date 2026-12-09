[전체 목차](../README.md) · [← 12주차](../week12/README.md) · [14주차 →](../week14/README.md)

# 13주차 · PhysX 4.1 공용 Physics Interface · Depth of Field

![Week 13](https://img.shields.io/badge/Week-13-7c2d12?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-PhysX%204.1%20%C2%B7%20Half--res%20DoF-76B900?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-27-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!TIP]
> **핵심 성과:** UE 4.27 책임 구조를 기준으로 **PhysX 4.1 공용 물리 인터페이스**(World별 `PxScene` · 충돌 필터 · Sweep · CPU 파티클 쿼리)와 **Half-res Depth of Field(DoF)** 후처리 파이프라인을 함께 완성했습니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [grukall/Week13_Team7](https://github.com/grukall/Week13_Team7) | 공개 | [fa89060](https://github.com/grukall/Week13_Team7/tree/fa8906054a648c6519d5373f7a807828b222652a) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week13_Week13_Team7](https://github.com/KangIn-TechLab-Archive/Week13_Week13_Team7)

## 핵심 내용

- PhysX 4.1 SDK 빌드 연동, World별 `PxScene`, Component↔RigidBody 수명·Tick·충돌 필터·Physical Material
- 톤 매핑 전 HDR 파이프라인용 Half-res Depth of Field(CoC, 전경/배경 분리 Gather, 타일 범위 확장)
- *(팀원 구현)* Ragdoll, Cloth, Vehicle 개별 기능

## 내 기여

팀 전체가 공통으로 사용하는 **PhysX 4.1 공용 물리 계층**과 **Depth of Field(DoF) 후처리 파이프라인** 두 축을 담당했습니다.

### 1. PhysX 4.1 SDK 연동 및 공용 Physics Interface

- **구현 목적:** Ragdoll·Vehicle·게임플레이 Sweep·CPU 파티클이 동일한 `PxScene`과 충돌 필터 규칙 위에서 동작하도록 공용 물리 인터페이스를 구축했습니다.
- **설계와 동작:**
  - VS 속성 관리자에서 PhysX 구성을 선택하고, 이미 준비된 SDK 산출물이 있으면 재빌드를 생략하도록 빌드 파이프라인과 런타임 DLL 배포를 구성했습니다.
  - World별 `PxScene`·Dispatcher·공용 Worker를 연결하고, Component 등록/해제를 Box·Sphere·Capsule·Convex RigidBody 수명에 연동했습니다.
  - World Tick에서 중간 Substep 결과를 회수해 프레임 마지막에 Component Pose를 반영하고 Hit 이벤트를 전달하며, 충돌 채널/응답 필터·게임플레이 Sweep 교체·Physical Material 공유/오버라이드·CPU 파티클 오브젝트 쿼리까지 연결했습니다.
- 근거: [PhysX 구성·링크·DLL](https://github.com/grukall/Week13_Team7/commit/e08610b) · [World별 PxScene·Worker](https://github.com/grukall/Week13_Team7/commit/09bef51) · [Component-RigidBody 수명](https://github.com/grukall/Week13_Team7/commit/07c32ad) · [World Tick·Pose 반영](https://github.com/grukall/Week13_Team7/commit/58578b9) · [충돌 필터·Sweep 교체](https://github.com/grukall/Week13_Team7/commit/0879c4e) · [Physical Material](https://github.com/grukall/Week13_Team7/commit/70a1377) · [CPU 파티클 쿼리](https://github.com/grukall/Week13_Team7/commit/f0624b7) · [경사면 시연 씬](https://github.com/grukall/Week13_Team7/commit/53da5d2)

### 2. Half-res Depth of Field (DoF) 후처리 파이프라인

- **구현 목적:** 카메라 초점 거리와 조리개 설정에 따라 전경·배경 흐림을 물리 기반 CoC(Circle of Confusion)로 자연스럽게 표현하면서, 풀 해상도 Gather 비용을 절감하고자 했습니다.
- **설계와 동작:**
  - 카메라 심도 파라미터를 렌더 뷰에 전달하고, 부호 있는 CoC 계산을 진단 뷰와 후처리 패스로 통합했습니다.
  - Setup 패스에서 픽셀별 CoC를 저장·재사용하고, 입력과 Gather를 절반 해상도(Half-res)로 처리하며 전경(Foreground)과 배경(Background) Gather 출력을 분리해 톤 매핑 전 HDR 장면에 합성했습니다.
- **해결한 문제:** 전경 객체 경계에서 배경으로 번지는 흐림이 잘리는 문제를 해결하기 위해 타일별 전경·배경 CoC 범위를 확장(Dilate)해 Gather에 전달하도록 개선했습니다.
- 근거: [카메라 심도·CoC 통합](https://github.com/grukall/Week13_Team7/commit/2ab011f) · [전경/배경 심도 셰이더](https://github.com/grukall/Week13_Team7/commit/1ab6eea) · [HDR 톤매핑 전 합성](https://github.com/grukall/Week13_Team7/commit/c9cd0c8) · [전경/배경 Gather 분리](https://github.com/grukall/Week13_Team7/commit/50c6792) · [Half-res Gather·합성](https://github.com/grukall/Week13_Team7/commit/0a658e5) · [타일 전경·배경 범위 확장](https://github.com/grukall/Week13_Team7/commit/80d6641) · [DoF 시연 씬](https://github.com/grukall/Week13_Team7/commit/2ae70d7)
