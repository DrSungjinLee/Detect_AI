# General R&D Proposals

## 폴더 목적

특정 단일 프로젝트에 귀속되지 않는 **R&D 과제 제안서, 사업계획서, 연구계획서** 작업을 관리하는 폴더.

## 현재 진행 중인 과제 (예시)

| 과제명 | 지원기관 | 마감일 | 상태 |
|--------|---------|--------|------|
| (과제명) | (기관) | YYYY-MM-DD | 작성 중 |

## 작업 흐름

1. `00_Inbox/RawRequests/`에서 RFP 또는 공고문 수신
2. `02_KnowledgeBase/Grants/`에 원본 공고문 보관
3. 이 폴더에서 제안서 작성 작업 진행
4. 완성본은 `03_Outputs/Reports/`에 최종 버전 저장

## 활용 프롬프트 템플릿

- `02_KnowledgeBase/PromptTemplates/proposal_review_prompt.md`
- `02_KnowledgeBase/PromptTemplates/rfp_analysis_prompt.md`

## 관련 파일

| 파일 | 설명 |
|------|------|
| [AGENTS.md](AGENTS.md) | AI 에이전트 작업 규칙 |
| [CLAUDE.md](CLAUDE.md) | Claude Code 전용 규칙 |
| [GEMINI.md](GEMINI.md) | Gemini 활용 규칙 |
| [TODO.md](TODO.md) | 현재 진행 중인 과제 목록 |
| [CHANGELOG.md](CHANGELOG.md) | 제출/선정 이력 |
| [notes.md](notes.md) | 심사 피드백, 전략 메모 |
