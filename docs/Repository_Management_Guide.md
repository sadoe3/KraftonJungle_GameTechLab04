# Macaw Engine · Repository Management & Hard Forking Strategy (WEEK15+)

**작성자:** CHOI KANG IN (`sadoe3`)  
**Archive Organization:** [KangIn-TechLab-Archive](https://github.com/KangIn-TechLab-Archive)  
**공개 포트폴리오 인덱스:** [sadoe3/KraftonJungle_GameTechLab04](https://github.com/sadoe3/KraftonJungle_GameTechLab04)

> 이 문서는 **WEEK15+ ("Label it, Clean it, Seal it!")**의 **Repository 관리(Branch 구성 · Tag 정리 · Hard Forking 전략)** 기준과 적용 결과를 기록합니다.

---

## 1. Hard Forking 전략을 선택한 이유

GitHub의 일반 Fork(Soft Fork)는 원본 팀원 리포가 삭제되거나 비공개 전환될 때 연결 관계·접근성·기여 그래프에 제약을 받을 수 있습니다. 이를 방지하기 위해 팀원 소유 원본 리포와 GitHub Fork 관계를 분리한 독립 저장소(**Hard Fork**)로 별도 Organization(`KangIn-TechLab-Archive`)에 주차별 스냅샷을 영구 보존했습니다.

### Hard Fork 절차
1. 로컬 원본 저장소의 최종 검증 커밋(`HEAD`)을 기준으로 마일스톤 태그(`v1.0-weekXX-archive`)를 부여합니다.
2. `KangIn-TechLab-Archive` 아래에 독립 저장소(`WeekXX_<ProjectName>`)를 생성합니다.
   - 공개 범위 원칙: 원본이 비공개(`Private`)인 **Week 04**는 `Private`으로 유지하고, 나머지 14개 주차(Week 01~03, 05~15)는 `Public`으로 공개합니다.
3. 원본 `origin` 원격 설정은 건드리지 않고, 새 Archive URL로 기본 브랜치와 마일스톤 태그만 직접 푸시(`git push <archive-url> HEAD:refs/heads/<branch>`)합니다.

---

## 2. Branch 구성 및 정리 원칙 (최종 엔진 `Week15_GTLWeek15Team3`)

| 브랜치 구분 | 역할 | 정리(Seal it) 기준 |
| --- | --- | --- |
| `Develop` | 게임잼 최종 통합 기본 브랜치 (`1b55492e`) | Archive 리포의 기준 브랜치로 영구 보존 |
| `KangIn/GAS`, `KangIn/PlayerCombat` | 본인 기능 개발·PR 작업 브랜치 | `Develop` 병합 완료 확인 후 Archive에는 최종 통합 `Develop`만 보존 |
| `codex/*` (로컬 백업·실험 브랜치) | 개발 중 임시 실험·백업용 | Hard Fork 푸시 대상에서 제외해 깨끗한 히스토리 유지 |

---

## 3. Tag 규칙

- **주차별 아카이브 태그:** `v1.0-week01-archive` ~ `v1.0-week15-archive`
- **목적:** 공개 포트폴리오(`KraftonJungle_GameTechLab04`)와 `sources.json`이 참조하는 정확한 시점을 불변(immutable) 참조로 고정합니다.

---

## 4. 공개 포트폴리오 인덱스와의 연결

- [KraftonJungle_GameTechLab04](https://github.com/sadoe3/KraftonJungle_GameTechLab04)는 팀 전체 소스코드나 대용량 에셋을 복제하지 않고, `sources.json`과 주차별 `weekXX/README.md`를 통해 원본 저장소·고정 커밋 SHA·Archive Hard Fork URL을 연결합니다.
- 비공개 원본(Week 04)은 `🔒` 표기로 접근 제한을 명시하며 코드·에셋을 노출하지 않습니다.
