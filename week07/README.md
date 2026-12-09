[전체 목차](../README.md) · [← 6주차](../week06/README.md) · [8주차 →](../week08/README.md)

# 7주차 · Tile-Based Light Culling

![Week 07](https://img.shields.io/badge/Week-07-312e81?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-Compute%20Shader%20%C2%B7%20Forward%2B-5C2D91?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-31-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> Forward+ 파이프라인의 핵심인 Compute Shader 기반 Tile-Based Light Culling과 Depth Pre-Pass, 조명 디버그 시각화를 구현한 7주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [sadoe3/TechLabWeek7Team4](https://github.com/sadoe3/TechLabWeek7Team4) | 공개 | [f075900](https://github.com/sadoe3/TechLabWeek7Team4/tree/f075900b259089021325a59b1c61f8bbcdc85bfc) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week07_TechLabWeek7Team4](https://github.com/KangIn-TechLab-Archive/Week07_TechLabWeek7Team4)

## 핵심 내용

- Point / Spot / Directional Light 컴포넌트와 Phong/Blinn-Phong·Normal Map 조명 모델
- Depth Pre-Pass + Compute Shader 기반 Tile-Based Light Culling (Forward+)
- 타일별 활성 라이트 수 시각화(`FLightGridDebugRenderer`)

## 내 기여

**Compute Shader 파이프라인 확장**, **Depth Pre-Pass + Tile-Based Light Culling 구현**, **타일 디버그 렌더러 및 SpotLight 시각화/감쇠 수정**을 담당했습니다.

### 1. Compute Shader 바인딩 확장 및 Depth Pre-Pass

- **구현 목적:** 기존 그래픽스 패스 전용 렌더 커맨드 구조를 Compute Shader 기반 타일 컬링에 맞게 확장하고, 타일별 최소·최대 깊이(Min/Max Depth)를 확보하기 위해 Depth Pre-Pass를 도입했습니다.
- **설계와 동작:** 렌더 커맨드에 SRV 바인딩, `BindComputeUav`, `Dispatch` 메서드를 추가하고 Forward 패스 이전에 Depth Pre-Pass를 수행하도록 연결했습니다.
- 근거: [Compute Shader SRV 바인딩](https://github.com/sadoe3/TechLabWeek7Team4/commit/eee4a52) · [BindComputeUav·Dispatch 추가](https://github.com/sadoe3/TechLabWeek7Team4/commit/7b61efc) · [Depth Pre-Pass 추가](https://github.com/sadoe3/TechLabWeek7Team4/commit/679c5c7)

### 2. Tile-Based Light Culling 및 `FLightGridDebugRenderer`

- **구현 목적:** 다수의 동적 라이트가 배치된 씬에서 모든 픽셀이 전체 라이트를 순회하는 비용을 타일 단위 프러스텀/깊이 컬링으로 줄이고, 컬링 결과를 시각적으로 검증하고자 했습니다.
- **설계와 동작:** 화면을 타일로 분할해 Compute Shader에서 타일별 영향 라이트 인덱스 리스트를 작성하고, `FLightGridDebugRenderer`로 타일당 라이트 밀도를 히트맵처럼 오버레이 표시했습니다. Light Culling ON/OFF 토글도 추가해 성능·결과 비교가 가능하게 했습니다.
- **해결한 문제:** 라이트 반경(radius) 밖 거리의 라이트가 컬링에서 누락되던 셰이더 조건을 수정하고, 불필요한 `StructuredBuffer`를 일반 `Buffer`로 정리하며 타일 크기·SpotLight 감쇠(attenuation) 계수와 디버그 원/선 드로우를 보정했습니다.
- 근거: [Light Culling 구현](https://github.com/sadoe3/TechLabWeek7Team4/commit/b753709) · [FLightGridDebugRenderer 추가](https://github.com/sadoe3/TechLabWeek7Team4/commit/4159714) · [반경 거리 컬링 셰이더 수정](https://github.com/sadoe3/TechLabWeek7Team4/commit/346bbaa) · [Light Culling ON/OFF](https://github.com/sadoe3/TechLabWeek7Team4/commit/4fe23e1) · [Attenuation 수정](https://github.com/sadoe3/TechLabWeek7Team4/commit/1f16417)
