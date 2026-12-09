[전체 목차](../README.md) · [← 11주차](../week11/README.md) · [13주차 →](../week13/README.md)

# 12주차 · Crash Dump · PDB · Symbol Server

![Week 12](https://img.shields.io/badge/Week-12-7c2d12?style=flat-square)
![Tech](https://img.shields.io/badge/Tech-MiniDump%20%C2%B7%20SrcSrv%20%C2%B7%20SymStore-f97316?style=flat-square)
![Commits](https://img.shields.io/badge/Author%20Commits-16-blue?style=flat-square)
![Visibility](https://img.shields.io/badge/Repo-Public-2ea44f?style=flat-square)

> [!TIP]
> **핵심 성과:** 외부 프로세스 `CrashDumpWriter`(Shared Memory + Event IPC) + PDB Git Source Indexing + 원클릭 VS 디버거 런처(`OpenCrashDump`)까지 전 구간을 자동화하고, 과거 커밋의 소스 파일 자동 취득(`Succeeded retrieving file`)을 검증했습니다.

## 원본 저장소

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [sadoe3/TechLab_Week12_Team1](https://github.com/sadoe3/TechLab_Week12_Team1) | 공개 | [822ee3e](https://github.com/sadoe3/TechLab_Week12_Team1/tree/822ee3ee6e71fce03f07218a17e33f331ae62174) |

Hard Fork Archive: [KangIn-TechLab-Archive/Week12_TechLab_Week12_Team1](https://github.com/KangIn-TechLab-Archive/Week12_TechLab_Week12_Team1)

## 핵심 내용

- 외부 프로세스 기반 MiniDump 수집(SEH + CRT/C++ 런타임 진입점) 및 `CauseCrash`
- PDB Git Source Indexing(`SrcSrv`), SymStore 게시, VS 디버거 분석 런처 자동화
- *(팀원 구현)* Cascade 스타일 파티클 시스템

## 내 기여

UE 5.8.2 크래시 리포팅 구조를 참고해 **크래시 수집 → 심볼/소스 인덱싱 → 팀원 원클릭 디버깅 진입점**까지 전 구간을 구현했습니다.

### 1. 외부 프로세스 MiniDump Writer 및 SEH + CRT/C++ 런타임 수집

- **구현 목적:** 크래시가 발생한 프로세스 자체의 스택·힙이 손상되어 덤프 기록마저 실패하는 문제를 피하고, SEH로 잡히지 않는 CRT/C++ 런타임 종료까지 공통 수집 경로로 연결하고자 했습니다.
- **설계와 동작:** 별도 `CrashDumpWriter` 프로세스와 공유 메모리(Shared Memory) + Event IPC로 통신해 `Saved/Crashes`에 `.dmp`와 `Report.json`을 기록하고, 기록 완료 시 사유·저장 경로 다이얼로그를 표시합니다. Windows Top-level SEH 필터와 CRT/C++ 런타임 콜백을 공통 리포팅에 연결했습니다.
- 근거: [공통 Dump Writer](https://github.com/sadoe3/TechLab_Week12_Team1/commit/1637da4) · [외부 Process·IPC·수명](https://github.com/sadoe3/TechLab_Week12_Team1/commit/c7f6b5a) · [CauseCrash 명령](https://github.com/sadoe3/TechLab_Week12_Team1/commit/75f62db) · [CRT·C++ 런타임 연결](https://github.com/sadoe3/TechLab_Week12_Team1/commit/5ae5f34) · [저장 완료 Dialog](https://github.com/sadoe3/TechLab_Week12_Team1/commit/8e8b34a)

### 2. PDB Git Source Indexing(`SrcSrv`) 및 Symbol Store 게시 자동화

- **구현 목적:** 사후 디버깅 시 현재 로컬 워킹 트리가 바뀌었더라도 크래시가 발생한 과거 커밋의 정확한 소스 파일을 Visual Studio가 자동으로 열어볼 수 있게 했습니다.
- **설계와 동작:** `Build/SymbolStaging` 복사본에서 컴파일 체크섬과 Git 파일을 검증한 뒤 커밋·경로·취득 규칙을 PDB `SrcSrv` 스트림에 기록하고 `SymStore`에 게시합니다. `SlnGenerator` 단계에서 필수 SDK·심볼 도구를 자동 검사·설치하고 VS User Macro로 Post-build 게시를 ON/OFF할 수 있게 구성했습니다.
- 근거: [도구 Setup 자동화](https://github.com/sadoe3/TechLab_Week12_Team1/commit/df9d1b1) · [PDB Git Source Indexing](https://github.com/sadoe3/TechLab_Week12_Team1/commit/0047982) · [Symbol Store·VS 매크로](https://github.com/sadoe3/TechLab_Week12_Team1/commit/7876fc2) · [SlnGenerator 도구 Setup 연결](https://github.com/sadoe3/TechLab_Week12_Team1/commit/a7c1f92)

### 3. Dump 분석 VS 런처(`OpenCrashDump`) 자동화

- **구현 목적:** 팀원이 `.dmp` 파일만 드래그&드롭하면 심볼 서버 설정과 캐시 경로가 자동으로 적용된 Visual Studio 디버거가 열리도록 진입 장벽을 낮췄습니다.
- **해결한 문제:** VS 2026 `settings.json`의 `searchPaths` 갱신과 XML Category 형식, 로컬 Symbol Store 절대 경로 처리 이슈를 수정해 실제 VS 진단 체크박스 활성화 및 과거 커밋 소스 자동 취득(`Succeeded retrieving file`)을 검증했습니다.
- 근거: [VS 실행 자동화](https://github.com/sadoe3/TechLab_Week12_Team1/commit/9fe74c1) · [분석 서버 선택·VS 설정 자동화](https://github.com/sadoe3/TechLab_Week12_Team1/commit/c5c4017) · [VS 설정·Store 경로 적용 수정](https://github.com/sadoe3/TechLab_Week12_Team1/commit/5648b9890f2cff9242407c694b9f91568f92867d)
