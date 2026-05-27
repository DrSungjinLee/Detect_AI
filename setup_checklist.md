# 초기 환경 설정 체크리스트

> 이 파일은 AI Agent Workspace를 처음 구성할 때 필요한 도구 설치 및 설정을 확인하는 체크리스트다.

---

## 개발 환경

- [ ] **1. Git 설치 확인**
  - 확인: `git --version`
  - 설치: https://git-scm.com/download/win
  - 설정: `git config --global user.name "이름"` / `git config --global user.email "이메일"`

- [ ] **2. Node.js LTS 설치 확인**
  - 확인: `node --version` / `npm --version`
  - 설치: https://nodejs.org (LTS 버전 권장)

- [ ] **3. Python 3.10 이상 설치 확인**
  - 확인: `python --version`
  - 설치: https://www.python.org/downloads/
  - 권장: `python -m venv .venv` 으로 가상환경 사용

- [ ] **4. VS Code 또는 Cursor 설치 확인**
  - VS Code: https://code.visualstudio.com/
  - Cursor: https://cursor.sh/
  - 권장 확장: Python, Pylance, GitLens, Claude Dev

- [ ] **5. Docker Desktop 설치 확인**
  - 확인: `docker --version`
  - 설치: https://www.docker.com/products/docker-desktop/
  - n8n, Dify 로컬 실행 시 필요

---

## AI 도구

- [ ] **6. Claude Code 설치 확인**
  - 확인: `claude --version`
  - 설치: `npm install -g @anthropic-ai/claude-code`
  - 설정: Anthropic API 키 필요

- [ ] **7. Gemini CLI 설치 확인**
  - 확인: `gemini --version`
  - 설치: https://github.com/google-gemini/gemini-cli
  - 설정: Google Gemini API 키 필요

---

## 자동화 플랫폼

- [ ] **8. n8n 설치 또는 접속 확인**
  - Docker 로컬: `docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n`
  - 클라우드: https://n8n.io
  - 접속 확인: http://localhost:5678

- [ ] **9. Dify 설치 또는 접속 확인**
  - Docker 로컬: https://github.com/langgenius/dify (docker-compose 제공)
  - 클라우드: https://dify.ai
  - 접속 확인: http://localhost

---

## 연동 설정

- [ ] **10. API 키 발급 여부 확인**
  - [ ] OpenAI API 키 (ChatGPT)
  - [ ] Anthropic API 키 (Claude)
  - [ ] Google Gemini API 키
  - [ ] GitHub Personal Access Token
  - 발급 후 `99_Secrets/env_examples/.env.example`을 참고하여 `.env` 파일 생성

- [ ] **11. GitHub 저장소 연결 여부 확인**
  - 저장소 생성 후: `git init` → `git remote add origin <URL>`
  - `.gitignore` 적용 확인 (특히 `99_Secrets/` 제외 여부)
  - 첫 커밋 전 `git status`로 민감 파일 포함 여부 반드시 확인

- [ ] **12. Google Drive 백업 구조 확인**
  - Google Drive Desktop 설치 여부 확인
  - `99_Secrets/` 폴더를 동기화 제외 목록에 추가할 것
  - `00_Inbox/`, `03_Outputs/` 우선 동기화 권장

---

## 완료 후 다음 단계

1. 각 프로젝트 폴더의 `README.md`에 프로젝트 개요 작성
2. `AGENTS.md`의 내용을 읽고 팀원 또는 AI 에이전트와 공유
3. `daily_workflow.md`를 기반으로 일상 루틴 수립
4. `agentic_ai_stack.md`를 참고해 각 AI 도구의 역할 분담 확정
