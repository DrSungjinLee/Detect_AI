# AI Agent Workspace

> 작성일: 2026-05-27 | 버전: 1.0.0

## 목적

ChatGPT, Claude, Gemini를 함께 활용하는 개인 Agentic AI 작업환경.  
연구과제, 사업계획서, 논문, 코드, 자동화 작업을 프로젝트별로 관리한다.

## 폴더 구조

```
AI_Agent_Workspace/
├─ 00_Inbox/              새 자료 임시 보관 (PDFs, Images, MeetingNotes, RawRequests)
├─ 01_Projects/           프로젝트별 작업 공간
├─ 02_KnowledgeBase/      논문, 규정, 프롬프트 템플릿 등 참조 자료
├─ 03_Outputs/            완성된 산출물 (보고서, 슬라이드, 표, 다이어그램)
├─ 04_Code/               코드 저장소 (Python, Web, AI_Agents, n8n, Dify)
├─ 05_Automation/         자동화 워크플로우 (n8n, MCP, Schedulers, Webhooks)
├─ 06_Logs/               AI 에이전트별 대화 및 실행 로그
└─ 99_Secrets/            API 키 예시, 보안 정책 (실제 비밀정보 금지)
```

## 관리 원칙

- **원본 보존**: 원본 파일 직접 수정 금지, 복사본 또는 새 파일명 사용
- **비식별화 우선**: 의료·개인정보는 비식별화 전 외부 API 전송 금지
- **버전 관리**: 주요 변경사항은 각 프로젝트 CHANGELOG.md에 기록
- **AI 역할 분담**: agentic_ai_stack.md 참조

## 연동 도구

| 도구 | 주요 역할 |
|------|-----------|
| Claude Code | 코드 분석, 리팩토링, 문서 구조화 |
| ChatGPT | 기획, 전략, 사업계획서, 발표자료 |
| Gemini CLI | 긴 문서/PDF/이미지 검토, Google Drive 연동 |
| n8n | 반복 업무 자동화, 알림, 웹훅 |
| Dify | RAG 챗봇, 문서 기반 앱 프로토타입 |
| GitHub | 버전관리, 이슈관리, 코드 백업 |
| MCP | 파일시스템, GitHub, DB, 브라우저 연결 |

## 관련 문서

- [AGENTS.md](AGENTS.md) — 전체 에이전트 공통 작업 원칙
- [setup_checklist.md](setup_checklist.md) — 초기 환경 설정 체크리스트
- [daily_workflow.md](daily_workflow.md) — 일상 작업 흐름
- [agentic_ai_stack.md](agentic_ai_stack.md) — AI 도구별 역할 분담표
