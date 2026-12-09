[전체 목차](../README.md) · [← 1주차](../week01/README.md) · [3주차 →](../week03/README.md)

# 2주차 · Macaw Engine 기초

![Week 02](https://img.shields.io/badge/Week-02-1e3a5f?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-UObject%20%C2%B7%20Serialize%20%C2%B7%20Undo-00599C?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-27-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!NOTE]
> 자체 3D 게임 엔진 **Macaw**의 초기 아키텍처를 설계하고, Core(`UObject`, 컨테이너, 직렬화, Undo)와 Rendering 경계를 구축한 2주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [wewe231223/Macaw](https://github.com/wewe231223/Macaw) | 공개 | [3d51cb3](https://github.com/wewe231223/Macaw/tree/3d51cb3a61d4ca586856df00c61156427e5fca92) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week02_Macaw](https://github.com/KangIn-TechLab-Archive/Week02_Macaw)

## 핵심 내용

- 자체 `UObject` 계층, 커스텀 컨테이너(`TArray`, `TMap`, `TSet`), 메시지 채널 기반 엔진 코어
- DirectX 11 기반 기본 3D 씬 렌더링과 액터/컴포넌트 관리
- 씬 저장·불러오기(Serialization)와 에디터 Undo/Redo

## 내 기여

엔진 코어의 **객체 직렬화(Serialization)**, **에디터 Undo 시스템(`FUndoSystem`)**, **객체 조회 성능 및 커스텀 컨테이너 연동**을 담당했습니다.

### 1. `UObject` 기반 직렬화(Serialization) 구현

- **구현 목적:** 씬과 액터·컴포넌트 상태를 저장하고 다시 불러올 수 있는 일관된 직렬화 경로를 마련했습니다.
- **설계와 동작:** `UObject` 파생 클래스들이 `Serialize` 메서드를 오버라이드해 자신의 상태를 기록·복원하도록 구성했습니다.
- **해결한 문제:** 씬 로드 및 월드 리셋 시 미등록 `UObject` 참조와 로드 버그를 수정해 반복 저장·불러오기 안정성을 확보했습니다.
- 근거: [UObject Serialize 구현](https://github.com/wewe231223/Macaw/commit/6f45c44) · [로드 버그 수정](https://github.com/wewe231223/Macaw/commit/82268be) · [월드 리셋 수정](https://github.com/wewe231223/Macaw/commit/5f9cd52) · [미등록 UObject 이슈 수정](https://github.com/wewe231223/Macaw/commit/d8dfbfa)

### 2. 메시지 기반 `FUndoSystem` 및 단위 테스트

- **구현 목적:** 에디터에서 오브젝트 생성·삭제 및 상태 변경을 되돌릴 수 있는 Undo 메커니즘을 구현했습니다.
- **설계와 동작:** 월드 채널 메시지를 구독하는 `FUndoSystem`을 설계하고, 오브젝트 스폰과 제거 이벤트에 반응하도록 연결했습니다. 단위 테스트를 작성해 기본 동작을 검증했습니다.
- **해결한 문제:** `std::vector` 의존을 엔진 커스텀 `TArray`로 통일하고, `TMap`/`TSet`에 커스텀 할당자를 연결했습니다. 또한 `GObjects`에서 GUID 검색을 선형 탐색 대신 `Map`으로 전환해 `FindByGUID` 성능을 개선했습니다.
- 근거: [Undo 기본 메커니즘](https://github.com/wewe231223/Macaw/commit/4bce4b0) · [Undo 단위 테스트](https://github.com/wewe231223/Macaw/commit/daa6f69) · [스폰·제거 Undo 연동](https://github.com/wewe231223/Macaw/commit/aa8ca91) · [GObjects GUID Map 최적화](https://github.com/wewe231223/Macaw/commit/13e79bf) · [TMap/TSet 커스텀 할당자](https://github.com/wewe231223/Macaw/commit/35b6fad)
