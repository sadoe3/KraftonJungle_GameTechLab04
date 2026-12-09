[전체 목차](../README.md) · [← 9주차](../week09/README.md) · [11주차 →](../week11/README.md)

# 10주차 · FBX Importer

![Week 10](https://img.shields.io/badge/Week-10-14532d?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-FBX%20SDK%20%C2%B7%20Binary%20Bake-22c55e?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-13-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> Autodesk FBX SDK를 엔진에 연동해 외부 스켈레탈 메시·본 계층·스킨 웨이트·머티리얼·임베디드 텍스처를 엔진 바이너리 에셋으로 변환·로드하는 파이프라인을 구축한 10주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Seokwon-Park/Techlab4_Week10_Team3](https://github.com/Seokwon-Park/Techlab4_Week10_Team3) | 공개 | [936bdeb](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/tree/936bdebcd54815dd90b73c31b46c07659369eece) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week10_Techlab4_Week10_Team3](https://github.com/KangIn-TechLab-Archive/Week10_Techlab4_Week10_Team3)

## 핵심 내용

- FBX SDK 기반 스켈레탈 메시 임포트 및 바이너리 에셋 베이크/런타임 로드
- *(팀원 구현)* CPU Skinning, Leader Pose, Decal, SkeletalMesh Viewer

## 내 기여

**FBX SDK 빌드 연동부터 메시·스켈레톤·스킨 웨이트 추출, 바이너리 에셋 포맷(v3)·임베디드 텍스처·좌표계 정규화, 에디터 Import UI**까지 **FBX Importer 전체 파이프라인**을 구현했습니다.

### 1. FBX 씬 로드 및 메시·스켈레톤·스킨 웨이트 추출

- **구현 목적:** DCC 툴(Blender/Maya 등)에서 내보낸 `.fbx` 파일의 정점·머티리얼·본 계층·바인드 포즈·정점별 스킨 가중치를 엔진 스켈레탈 메시 구조로 정확히 변환하고자 했습니다.
- **설계와 동작:** Premake에 FBX SDK 설정을 연동하고, `FbxManager`/`FbxScene` 로드·해제 → 메시·머티리얼 추출 → 스켈레톤 계층·바인드 포즈 추출 → 본별 스킨 웨이트 조립 순서로 파이프라인을 모듈화했습니다.
- 근거: [FBX SDK·Premake 설정](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/1d53834) · [FBX 씬 로드·정리](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/4c5faf2) · [메시·머티리얼 추출](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/adb60e9) · [스켈레톤·바인드 포즈 추출](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/429ec45) · [스킨 웨이트·스켈레탈 메시 조립](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/08393a9)

### 2. 바이너리 에셋 베이크(v3), 좌표 정규화 및 에디터 연동

- **구현 목적:** 매 실행마다 무거운 FBX 파싱을 반복하지 않도록 엔진 전용 바이너리 에셋으로 베이크하고, 에디터에서 즉시 임포트·배치할 수 있게 했습니다.
- **설계와 동작:** `FSkeletalMeshSection`과 `FSkeletalMaterialSlot` 구조를 도입하고, 임베디드 FBX 텍스처 추출(베이크 버전 3)과 에디터 Import 메뉴·Details 패널 선택 UI를 연결했습니다.
- **해결한 문제:** 리지드(비-스킨드) FBX 메시의 변환이 어긋나던 문제를 바인드 공간 베이크로 해결했고, DCC별 축·단위 차이를 `DeepConvertScene`으로 일괄 정규화했습니다.
- 근거: [바이너리 에셋 임포트·런타임 로드](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/6b68ff8) · [Import 메뉴·Details 선택](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/a71eccf) · [리지드 메시 바인드 공간 베이크](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/85b14e6) · [Section/MaterialSlot 리팩토링](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/cd5faa8) · [임베디드 텍스처·v3](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/78a9b26) · [DeepConvertScene 정규화](https://github.com/Seokwon-Park/Techlab4_Week10_Team3/commit/3f67c82)
