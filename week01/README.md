[전체 목차](../README.md) · [2주차 →](../week02/README.md)

# 1주차 · The Last Circle

![Week 01](https://img.shields.io/badge/Week-01-1f2937?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-DirectX%2011%20%C2%B7%20C%2B%2B-107C10?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public%20Archive-2ea44f?style=flat-square)

> [!NOTE]
> DirectX 11 기반으로 제한된 시간 안에 2D/3D 탑다운 생존 슈팅 게임 「The Last Circle」을 처음부터 제작한 1주차 팀 프로젝트입니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [KangIn-TechLab-Archive/Week01_TheLastCircle](https://github.com/KangIn-TechLab-Archive/Week01_TheLastCircle) | 공개 | [87e7146](https://github.com/KangIn-TechLab-Archive/Week01_TheLastCircle/tree/87e7146cb4124bf640c7c129182ea0183d12e9f2) |

## 핵심 내용

- DirectX 11 렌더링 루프와 도형/스프라이트 기반 게임 화면 구성
- 플레이어 이동·전투, 원거리/근접 적 스폰, 경험치·폭탄·회복·자석 아이템 드롭
- 스킬(투사체) 시스템, 충돌 판정, 사운드 및 ImGui 기반 게임 UI

## 내 기여

1주차에서는 게임의 기본 렌더링 흐름과 플레이어 스킬(투사체) 구조를 중심으로 기능 책임을 나누어 구현했습니다.

### 1. DirectX 11 Renderer 구성

- **구현 목적:** 게임 루프와 독립적으로 화면에 캐릭터·적·투사체·이펙트를 그릴 수 있는 기본 DirectX 11 렌더러를 구축했습니다.
- **설계와 동작:** `Renderer.h/.cpp`와 `ShaderW0.hlsl`을 중심으로 디바이스 초기화, 정점·상수 버퍼 갱신, 도형(`Shapes.h`) 및 월드 오브젝트 드로우 호출을 분리했습니다.
- **해결한 문제:** 게임 로직과 렌더링 상태 관리가 한 파일에 뒤섞이지 않도록 책임 경계를 나누어, 팀원들이 캐릭터·아이템·UI를 병렬로 붙일 수 있는 기반을 마련했습니다.

### 2. 스킬(투사체) 계층 및 동작 구현

- **구현 목적:** 뱀파이어 서바이버즈 스타일의 다양한 자동 공격 스킬(도끼, 성경 회전, 마늘 범위, 기본 탄환 등)을 일관된 인터페이스로 확장하고자 했습니다.
- **설계와 동작:** 공통 `Projectile.h` 인터페이스 아래 `ProjectileAxe`, `ProjectileBible`, `ProjectileGarlic`, `ProjectilePlayer`, `ProjectileEnemy`로 파생 클래스를 분리해 각 스킬의 궤적·수명·충돌 규칙을 독립적으로 갱신하도록 구성했습니다.
- **해결한 문제:** 스킬 추가 시 `GameManager`의 분기 코드가 비대해지는 문제를 다형성 기반 투사체 구조로 정리했습니다.
