[전체 목차](../README.md) · [← 5주차](../week05/README.md) · [7주차 →](../week07/README.md)

# 6주차 · PIE · Fog · FXAA

![Week 06](https://img.shields.io/badge/Week-06-312e81?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-SceneDepth%20%C2%B7%20HeightFog%20%C2%B7%20FXAA-5C2D91?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-10-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 에디터 내 플레이(Play In Editor)와 화면 공간 후처리 효과(Scene Depth, Exponential Height Fog, FXAA)를 엔진 렌더 파이프라인에 연결한 6주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Kimyoungkyun-jg/week6_team5](https://github.com/Kimyoungkyun-jg/week6_team5) | 공개 | [363772a](https://github.com/Kimyoungkyun-jg/week6_team5/tree/363772ac9db6c829c581963dfcd2d4087ec9521f) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week06_week6_team5](https://github.com/KangIn-TechLab-Archive/Week06_week6_team5)

## 핵심 내용

- Play In Editor(PIE) 실행·복귀 흐름과 게임플레이 컴포넌트(Rotating/Projectile Movement)
- Scene Depth 패스 및 깊이 시각화 뷰 모드
- Exponential Height Fog 컴포넌트 및 FXAA 후처리 안티앨리어싱

## 내 기여

후처리 파이프라인의 기반이 되는 **Scene Depth 렌더 패스**, **Exponential Height Fog**, **FXAA 패스 및 Search Step 개선**을 구현했습니다.

### 1. Scene Depth 전용 렌더러 및 깊이 시각화 뷰 모드

- **구현 목적:** 높이 안개 등 깊이 기반 후처리 효과의 입력 데이터를 확보하고, 에디터에서 깊이 버퍼를 직접 육안 검증할 수 있는 뷰 모드를 제공하고자 했습니다.
- **설계와 동작:** Scene Depth 뷰 모드와 전용 렌더 패스 호출 골격을 추가하고, 깊이 버퍼를 샘플링해 시각화하는 패스를 구현했습니다.
- 근거: [Scene Depth 뷰 모드 골격](https://github.com/Kimyoungkyun-jg/week6_team5/commit/4b107c6) · [Scene Depth 렌더러·시각화 패스](https://github.com/Kimyoungkyun-jg/week6_team5/commit/10a58b4) · [Scene Depth 구현 완료](https://github.com/Kimyoungkyun-jg/week6_team5/commit/03c6c59)

### 2. Exponential Height Fog 컴포넌트 및 에디터 연동

- **구현 목적:** 카메라로부터의 거리와 월드 높이에 따라 자연스럽게 밀도가 변하는 지수 높이 안개(Exponential Height Fog)를 에디터에서 실시간 편집할 수 있도록 구현했습니다.
- **설계와 동작:** 높이 안개 컴포넌트를 렌더 호출 흐름에 연결하고, 에디터 Details 패널에서 밀도·높이 감쇠·색상 파라미터를 실시간 조정할 수 있도록 노출했습니다.
- 근거: [높이 안개 컴포넌트·렌더 연결](https://github.com/Kimyoungkyun-jg/week6_team5/commit/7cba2e3) · [에디터 Fog 수정 연동](https://github.com/Kimyoungkyun-jg/week6_team5/commit/a653805) · [Exponential Height Fog 구현](https://github.com/Kimyoungkyun-jg/week6_team5/commit/beda511)

### 3. FXAA 후처리 패스 및 Search Step 품질 개선

- **구현 목적:** Forward 렌더 결과의 계단 현상(Aliasing)을 낮은 비용으로 완화하고, 에디터·PIE 양쪽에서 토글 가능하게 구성했습니다.
- **설계와 동작:** SceneColor 버퍼 교환(Ping-pong) 구조를 도입해 FXAA 통과 출력 패스를 연결하고, 에디터·PIE 렌더 호출에 FXAA 설정을 연동했습니다.
- **해결한 문제:** 엣지 탐색 단계(Search Step)를 개선해 대각선 윤곽선의 품질 저하와 블러 번짐을 줄였습니다.
- 근거: [FXAA 설정·호출 골격](https://github.com/Kimyoungkyun-jg/week6_team5/commit/ada1fdf) · [FXAA 출력·SceneColor 교환](https://github.com/Kimyoungkyun-jg/week6_team5/commit/6fa1890) · [FXAA 구현](https://github.com/Kimyoungkyun-jg/week6_team5/commit/e3ecb0d) · [FXAA Search Step 개선](https://github.com/Kimyoungkyun-jg/week6_team5/commit/b6fb3bf)
