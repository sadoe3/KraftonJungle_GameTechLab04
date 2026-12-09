[전체 목차](../README.md) · [← 13주차](../week13/README.md) · [15주차 →](../week15/README.md)

# 14주차 · Terrain Physics (PhysX 5.9.1)

![Week 14](https://img.shields.io/badge/Week-14-7c2d12?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-PhysX%205.9.1%20Heightfield%20%C2%B7%2060Hz%20Vehicle-76B900?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-30-blue?style=flat-square)
![Tests](https://img.shields.io/badge/Regression-265%20%2B%20Lua%2045%20%2B%20NoCol%2030%20PASS-2ea44f?style=flat-square)

> [!TIP]
> **핵심 성과:** Z-up Landscape 조각 높이를 Y-up `PxHeightField` 정적 충돌면으로 무오차 변환하고, 에디터 피킹·LOD 표면 외곽선·`NoCollision` 전용 선택·캐릭터 경사 보정·60Hz 고정 스텝 차량 주행까지 연결해 **회귀 7종 265개 · Lua 45개 · NoCollision 30개**를 통과했습니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [akghxhs55/Techlab4_Week14_Team3](https://github.com/akghxhs55/Techlab4_Week14_Team3) | 공개 | [d34bbce](https://github.com/akghxhs55/Techlab4_Week14_Team3/tree/d34bbce92e3eee9ae4e49484d7bac8e51ea7a989) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week14_Techlab4_Week14_Team3](https://github.com/KangIn-TechLab-Archive/Week14_Techlab4_Week14_Team3)

## 핵심 내용

- Landscape 조각별 PhysX 5.9.1 Heightfield 생성·등록·수명 관리 및 월드 높이/충돌 질의
- 에디터 지형 피킹, 표면을 따르는 LOD 외곽선/와이어프레임 선택 표시, 캐릭터 경사·차량 주행
- *(팀원 구현)* Terrain Rendering(Geomorphing·CDLOD·Splat), Navigation(Recast/Detour·A*·Funnel), 레벨 전환

## 내 기여

UE 4.27과 PhysX 5.9.1을 기준으로 **Terrain Physics 전 과정**을 구현하고, 회귀 7종 265개·Lua 45개·고정 스텝·NoCollision 30개 자동 검사로 검증했습니다.

### 1. PhysX 5.9.1 Heightfield 생성·좌표 변환 및 씬 질의

- **구현 목적:** Z-up 엔진의 Landscape 조각 높이 배열(`CollisionHeightData`)을 Y-up 로컬 축을 쓰는 `PxHeightField`로 오차 없이 변환해 충돌·레이캐스트·높이 조회에 활용하고자 했습니다.
- **설계와 동작:** 샘플 행 반전(`row = Q - i, col = j`)과 회전 전 shape 로컬 이동(`-QΔx`), 그리고 actor 고정 기저 회전 `(x,y,z) → (-x,z,y)`을 조합해 원본 정점과 물리 정점을 일치시켰습니다. 게임 월드 질의를 `PxScene` 쿼리로 교체하고, `PxMeshQuery::getTriangle`으로 실제 삼각형 면 노멀(`ImpactNormal`)을 추출해 경사 판정과 접촉 노멀(`Normal`)을 분리했습니다.
- 근거: [PhysX Scene Query 기반](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/b44b18f) · [Heightfield 생성](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/36621ef) · [Heightfield Body 수명 관리](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/14e04ec) · [월드 위치 높이 조회](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/f36e49a)

### 2. 에디터 지형 피킹, 표면 외곽선 표시 및 NoCollision 선택

- **구현 목적:** 에디터에서 지형 조각을 클릭했을 때 정확한 월드 위치·면 노멀·경사를 로그로 확인하고, 선택한 조각이 현재 렌더 LOD 표면을 따라 강조되도록 했습니다.
- **설계와 동작:** `FLandscapeSceneProxy::DrawSectionSelection`에서 표면과 동일한 정점 셰이더를 사용해 일반 뷰는 4변 Line Strip, Wireframe 뷰는 삼각형 격자를 선택 색으로 그렸습니다.
- **해결한 문제:** `NoCollision`으로 설정된 지형 조각이 에디터에서 선택되지 않던 문제를 해결하기 위해, 에디터 전용 선택 shape를 씬 밖에서 직접 `PxGeometryQuery::raycast`로 질의하도록 분리했습니다.
- 근거: [에디터 지형 피킹](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/d3e20ef) · [표면 높이 외곽선](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/034a280) · [와이어프레임 강조](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/bfce87f) · [NoCollision 조각 선택](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/2d0f9ca) · [뷰포트·Details 동기화](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/efc9675)

### 3. 캐릭터 경사 판정 보정 및 60Hz 고정 스텝 차량 주행

- **구현 목적:** 지형 경사면에서 캐릭터와 차량이 안정적으로 주행·착지할 수 있도록 물리 스텝과 경계 보정을 정비했습니다.
- **해결한 문제:** 캐릭터 낙하 중 비의도 상승·보행 경계 발 묻힘·잔여 수직 속도를 보정하고, 프레임레이트 변동에 따른 차량 지형 침하 문제를 1/60초 고정 스텝 누적(프레임당 최대 6스텝)과 종료 시 타이어 연기 파티클 중복 해제 수정으로 해결했습니다.
- 근거: [캐릭터 경사 판정](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/2a373fd) · [경계 발 묻힘·상승 보정](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/267da6a) · [60Hz 고정 스텝·휠 리그](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/9e02c3d) · [Lua 피킹·노멀 로그](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/d516080) · [Ferrari 주행 데모 씬](https://github.com/akghxhs55/Techlab4_Week14_Team3/commit/6284357)
