# API 키 관리 가이드

> 실제 API 키는 이 파일에 작성하지 마라. 이 파일은 관리 절차 안내용이다.

---

## 필요한 API 키 목록

| 서비스 | 발급처 | 용도 | 환경변수명 |
|--------|--------|------|------------|
| OpenAI (ChatGPT) | https://platform.openai.com/api-keys | ChatGPT API 호출 | `OPENAI_API_KEY` |
| Anthropic (Claude) | https://console.anthropic.com/ | Claude API, Claude Code | `ANTHROPIC_API_KEY` |
| Google Gemini | https://aistudio.google.com/app/apikey | Gemini CLI, Gemini API | `GEMINI_API_KEY` |
| GitHub | https://github.com/settings/tokens | 저장소 접근, MCP 연동 | `GITHUB_TOKEN` |
| n8n | n8n 설정 > API Keys | 워크플로우 API 호출 | `N8N_API_KEY` |
| Dify | Dify 앱 설정 > API | RAG 앱 호출 | `DIFY_API_KEY` |

---

## API 키 보관 방법

### 로컬 개발 환경
1. `99_Secrets/env_examples/.env.example`을 `99_Secrets/DO_NOT_UPLOAD/.env`로 복사
2. `.env` 파일에 실제 값 입력
3. 코드에서 `python-dotenv` 또는 `os.environ`으로 읽기
4. `.gitignore`에 `.env` 포함 여부 반드시 확인

### Windows 시스템 환경변수 설정 (대안)
```powershell
# PowerShell에서 설정 (재시작 후 유효)
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "실제키값", "User")
```

---

## 보안 수칙

- [ ] API 키를 코드에 직접 하드코딩하지 않는다
- [ ] API 키를 이메일, 슬랙, 채팅으로 전송하지 않는다
- [ ] Git 커밋 전 `git diff`로 민감정보 노출 여부 확인
- [ ] GitHub에 올라간 경우: 즉시 해당 키 폐기 후 재발급
- [ ] 프로젝트 종료 시 불필요한 API 키 비활성화

---

## 키 유출 시 대응 절차

1. 해당 서비스 콘솔에서 즉시 키 폐기(Revoke)
2. 새 키 재발급
3. 노출 경로(Git 히스토리 등) 확인 및 제거
4. `git filter-branch` 또는 BFG Repo Cleaner로 히스토리 정리
5. 관련자에게 사고 사실 공유
