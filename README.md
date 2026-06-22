# claude-video

[fitogether-claude-tools](https://github.com/geonwookim-fitogether/fitogether-claude-tools)의
Claude Code 스킬 모음을 **이 repo 안에 직접 포함(vendor)** 한 프로젝트입니다.

스킬 파일이 `.claude/skills/` 에 그대로 들어있어서, 마켓플레이스 등록이나 전역 설치
없이도 이 repo를 여는 누구나(웹/클라우드 세션 포함) 바로 스킬을 쓸 수 있습니다.

## 포함된 스킬 (11개)

| 스킬 | 무엇을 해주나요 |
|------|----------------|
| `agent-memory` | 세션 작업을 로컬에 저장하고 다음 세션에서 필요한 맥락만 복원 |
| `andrepathy` | AI의 흔한 코딩 실수 4가지를 막는 코딩 규칙 |
| `claude-video` | 영상 다운로드·프레임/자막 추출·멀티모달 분석 |
| `find-skill` | 목적에 맞는 스킬을 카탈로그에서 찾아줌 |
| `firmware-map` | 펌웨어/임베디드 C 코드베이스를 인터랙티브 HTML로 시각화 |
| `frontend-design` | 'AI 슬롭' 디자인을 막고 세련된 UI 결과물 유도 |
| `humanizer` | AI 문체를 제거하고 자연스러운 사람 말투로 재작성 |
| `remotion` | React 기반 영상 제작의 타이밍·싱크 오류 교정 |
| `skill-creator` | 새 스킬을 코드·테스트·패키징까지 자동 생성 |
| `superpower` | 스펙→계획→테스트를 강제하는 시니어 개발 워크플로 |
| `understand` | 코드베이스 의존성 지식 그래프 생성 및 시각화 |

## 사용법

이 repo를 Claude Code에서 열면 위 스킬들이 자동으로 인식됩니다.
직접 부르려면 `/superpower` 처럼 스킬 이름을 입력하면 됩니다.

## 스킬 업데이트

원본([fitogether-claude-tools](https://github.com/geonwookim-fitogether/fitogether-claude-tools))이
바뀌면 아래 스크립트로 이 repo의 스킬을 최신화할 수 있습니다.

```bash
curl -sSL https://raw.githubusercontent.com/geonwookim-fitogether/fitogether-claude-tools/main/scripts/install-into-repo.sh | bash
```

이 스크립트는 현재 repo의 `.claude/skills/` 에 11개 스킬 전부를 내려받아 덮어씁니다.
