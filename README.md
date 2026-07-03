# Fable Protocol — Sonnet/Opus에서 Fable 5처럼 동작하게 하는 문서 세트

Claude Fable 5의 사고방식·작업 처리 방식·검증 규율을 행동 명세로 증류한 문서들이다.
Sonnet, Opus 등 다른 모델로 Claude Code를 돌릴 때 이 문서들을 로드하면 Fable 5의 작업 패턴을 따라 동작한다.

## 구성

| 파일 | 역할 |
|---|---|
| `CLAUDE.md` | 핵심 행동 명세. 세션마다 자동 로드되는 상시 규칙 (사고방식, 자율 진행, 커뮤니케이션, 검증, 안티패턴) |
| `.claude/skills/fable-plan/` | 착수 전 계획 절차 (정찰 → 미지 해소 → 완료 기준 사전 정의) |
| `.claude/skills/fable-verify/` | 구현 후 적대적 자기검증 절차 (주장 목록화 → 구동 관찰 → 자기 반박) |
| `.claude/skills/fable-review/` | 다각도 코드 리뷰 절차 (렌즈별 탐색 → 실패 시나리오 → 적대적 확인) |
| `.claude/skills/fable-orchestrate/` | 멀티에이전트·동적 워크플로 설계 절차 (관점 분산 → 적대적 검증 → 고갈까지 반복) |

## 설치

### 방법 A — 특정 프로젝트에 적용

프로젝트 루트에 복사한다:

```
내프로젝트/
├── CLAUDE.md                     ← 이 폴더의 CLAUDE.md 복사
└── .claude/
    └── skills/                   ← 이 폴더의 .claude/skills/ 복사
        ├── fable-plan/SKILL.md
        ├── fable-verify/SKILL.md
        ├── fable-review/SKILL.md
        └── fable-orchestrate/SKILL.md
```

프로젝트에 이미 CLAUDE.md가 있으면 내용을 병합하거나, 다음 두 단계로 import한다:

1. 이 폴더의 CLAUDE.md를 프로젝트의 `docs/fable-protocol.md`로 복사한다.
2. 기존 CLAUDE.md 상단에 다음 한 줄을 추가한다:

```markdown
@docs/fable-protocol.md
```

### 방법 B — 모든 프로젝트에 전역 적용

사용자 홈의 Claude 설정 폴더에 복사한다:

- `CLAUDE.md` → `~/.claude/CLAUDE.md` (Windows: `C:\Users\<이름>\.claude\CLAUDE.md`)
- skills → `~/.claude/skills/` (Windows: `C:\Users\<이름>\.claude\skills\`) 아래로 각 폴더 복사

전역 CLAUDE.md는 모든 세션에 로드되므로, 다른 전역 규칙이 이미 있다면 병합한다.

## 사용

- CLAUDE.md 규칙은 자동 적용된다 — 별도 호출 불필요.
- 스킬은 모델이 상황에 맞게 자동 선택하지만, 직접 호출도 가능하다:
  - `/fable-plan` — 구현 착수 전
  - `/fable-verify` — 완료 보고 전
  - `/fable-review` — 코드 리뷰
  - `/fable-orchestrate` — 서브에이전트 팬아웃 설계

## 유지보수

- 규칙을 수정할 때는 CLAUDE.md의 "핵심 5원칙"과 충돌하지 않는지 확인한다 — 스킬들은 모두 이 5원칙의 절차화다.
- 새 스킬을 추가하면 CLAUDE.md §7의 스킬 표에도 한 줄 추가한다.
