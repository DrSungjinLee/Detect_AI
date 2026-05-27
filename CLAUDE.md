# CLAUDE.md — AI Agent Workspace 루트

> 이 파일은 Claude Code가 `D:\AI_Agent_Workspace` 루트에서 실행될 때 읽는 규칙 파일이다.
> 각 프로젝트 폴더에도 별도 `CLAUDE.md`가 있으며, 해당 폴더에서 실행 시 그 파일이 우선 적용된다.

---

## 1. 이 워크스페이스 구조 개요

```
AI_Agent_Workspace/
├─ 00_Inbox/          새 자료 임시 보관
├─ 01_Projects/       프로젝트별 작업 공간 (각 폴더에 CLAUDE.md 있음)
├─ 02_KnowledgeBase/  논문, 규정, 프롬프트 템플릿
├─ 03_Outputs/        완성 산출물
├─ 04_Code/           코드 저장소
├─ 05_Automation/     n8n, MCP, 자동화 워크플로우
├─ 06_Logs/           AI 에이전트 로그 (Git 제외)
└─ 99_Secrets/        보안 정책 및 예시 파일 (.env 실제값 금지)
```

## 2. 분석 시작 원칙

- 루트에서 작업 시작 시 **전체 폴더 구조를 먼저 파악**하고 해당 프로젝트 폴더를 특정한다.
- 특정 프로젝트 작업이면 해당 폴더의 `CLAUDE.md`와 `AGENTS.md`를 먼저 읽는다.
- 모든 분석은 요약 → 세부 내용 순서로 제시한다.

## 3. 계획 우선 원칙

- **큰 수정 전 반드시 변경 계획을 제시**하고 사용자 승인을 받는다.
- 계획에는 수정 파일 목록, 변경 이유, 예상 영향 범위를 포함한다.

## 4. 명령어 안전 규칙

다음 명령어는 **사용자 명시적 승인 없이 절대 실행하지 않는다**:

```
파일 시스템: rm / del / rmdir /s / Remove-Item -Recurse -Force
Git:         git reset --hard / git clean -fd / git push --force
DB:          DROP TABLE / DELETE FROM (WHERE 없는 경우)
Windows:     format / diskpart
```

## 5. 파일 수정 원칙

- 수정 전: **왜 수정하는지** 먼저 설명한다.
- 기존 파일 재작성 전: 반드시 현재 내용 확인(Read) 후 작업.
- 수정 후: 변경 파일, 변경 내용, 테스트 방법을 요약한다.
- 중요 파일 덮어쓰기 시: `_backup_YYYYMMDD` 접미사 백업 먼저 제안.

## 6. 보안 원칙

- `99_Secrets/` 폴더의 실제 비밀정보는 Git에 커밋하지 않는다.
- API 키, 비밀번호, 토큰을 코드나 문서에 직접 작성하지 않는다.
- `.env.example`은 placeholder만 포함. 실제 값은 `99_Secrets/DO_NOT_UPLOAD/.env`에 보관.
- 커밋 전 필수 실행:
  ```powershell
  git diff --cached | Select-String -Pattern "(api_key|secret|password|token)" -CaseSensitive:$false
  ```

## 7. 의료·개인정보 보호

- 환자정보, 병원 내부자료, 개인식별정보는 **비식별화 전 외부 API로 전송하지 않는다.**
- 의심스러운 파일은 작업 전 사용자에게 확인 요청.
- 의료 AI 코드: 데이터 누수(data leakage) 및 train/val/test 환자 단위 분리 점검.

## 8. Python 프로젝트

- 코드 작업 전 `requirements.txt` 또는 `pyproject.toml` 존재 여부 확인.
- 가상환경(`.venv`) 활성화 상태 확인 후 패키지 설치 제안.
- 실험 코드: 랜덤 시드, 실행 환경, 입력/출력 경로를 기록한다.

## 9. 출력 형식

- 분석 결과는 **표, 체크리스트, 단계별 실행안** 형태로 정리.
- 불확실한 내용은 "확인 필요" 또는 "추정"으로 명시.
- 한국어를 기본 언어로 사용한다.

## 10. Git 작업 기본 루틴

```powershell
# 작업 전
git status

# 커밋 전 보안 검사
git diff --cached | Select-String -Pattern "(api_key|secret|password|token)" -CaseSensitive:$false

# 커밋
git add [파일명]      # git add . 또는 git add -A 사용 금지 (민감파일 포함 위험)
git commit -m "메시지"
```

## 11. 프로젝트별 전용 규칙 파일

| 프로젝트 | CLAUDE.md 경로 |
|---------|---------------|
| AI2U | `01_Projects/AI2U/CLAUDE.md` |
| C-LINK XR Dermatology | `01_Projects/C-LINK_XR_Dermatology/CLAUDE.md` |
| Rapago DDI App | `01_Projects/Rapago_DDI_App/CLAUDE.md` |
| Cell Image AI | `01_Projects/Cell_Image_AI/CLAUDE.md` |
| Valhalla Project | `01_Projects/Valhalla_Project/CLAUDE.md` |
| General R&D Proposals | `01_Projects/General_RnD_Proposals/CLAUDE.md` |
