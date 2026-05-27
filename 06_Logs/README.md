# 06_Logs — AI 에이전트 로그

## 목적
Claude, Gemini, ChatGPT, n8n 등 각 도구의 실행 로그 및 대화 기록을 보관하는 폴더.

## 하위 폴더

| 폴더 | 용도 |
|------|------|
| `ClaudeCode/` | Claude Code 세션 로그, 주요 대화 기록 |
| `GeminiCLI/` | Gemini CLI 실행 로그, 문서 분석 결과 |
| `ChatGPT/` | ChatGPT 대화 내보내기, 주요 결과 |
| `WorkflowRuns/` | n8n, Dify 등 자동화 실행 기록 |

## 넣어야 할 파일
- 중요한 AI 대화 내보내기 (텍스트/JSON)
- 자동화 실행 결과 요약
- 오류 로그 및 해결 기록

## 넣으면 안 되는 파일
- 환자정보, 개인정보가 포함된 대화 로그
- API 키가 노출된 로그
- 용량이 매우 큰 원시 로그 파일

## 파일명 규칙
- `YYYYMMDD_HHMMSS_도구_작업.txt`
- 예: `20260527_143000_Claude_코드분석.md`

## 주기적 정리
- 1개월 이상 된 로그는 검토 후 삭제 또는 `_archived/` 폴더로 이동
- `.gitignore`에 의해 Git 추적 제외됨 (로컬 보관 전용)
