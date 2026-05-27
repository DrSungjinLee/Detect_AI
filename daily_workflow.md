# 일상 작업 흐름 (Daily Workflow)

> AI Agent Workspace를 활용한 하루 작업 흐름 가이드

---

## 아침 루틴 (시작 전)

1. **00_Inbox에 새 자료 저장**
   - 어제 받은 이메일 첨부파일, PDF, 회의록 등을 적절한 하위 폴더에 분류
   - `PDFs/`, `Images/`, `MeetingNotes/`, `RawRequests/` 중 선택
   - 파일명: `YYYYMMDD_내용_출처.확장자` 형식 권장

2. **오늘 할 일 확인**
   - 해당 프로젝트의 `TODO.md` 열기
   - 우선순위 상위 3개 항목 선정

---

## 작업 흐름

### Step 1: 방향성 정리 (ChatGPT 활용)
- 새 과제, 기획, 전략 방향을 ChatGPT와 논의
- 사업계획서 초안, 발표 자료 구조, 리서치 방향 설정
- 결과물은 해당 프로젝트 `notes.md` 또는 `03_Outputs/Drafts/`에 저장

### Step 2: 코드 및 문서 구조화 (Claude Code 활용)
- 코드 분석, 리팩토링, 기술 문서 작성
- 긴 문서의 논리 구조 검토 및 개선
- 프로젝트 구조 정리, TODO 정리
- 결과물은 `04_Code/` 또는 해당 프로젝트 폴더에 저장

### Step 3: 긴 문서 / PDF 검토 (Gemini 활용)
- 논문, 보고서, 규정 문서 등 긴 자료 요약
- PDF, 이미지, 도표 분석
- Google Drive 자료 연동 검토
- 결과물은 `02_KnowledgeBase/` 또는 `03_Outputs/Reports/`에 저장

### Step 4: 산출물 정리
- 완성된 보고서 → `03_Outputs/Reports/`
- 발표 자료 → `03_Outputs/Slides/`
- 데이터 표 → `03_Outputs/Tables/`
- 다이어그램/플로우차트 → `03_Outputs/Diagrams/`
- 초안 → `03_Outputs/Drafts/`

---

## 자동화 루틴

- 반복되는 업무(알림, 데이터 수집, 보고서 생성 등)는 `05_Automation/n8n/`에 워크플로우로 기록
- 새로운 자동화 아이디어는 `05_Automation/Schedulers/ideas.md`에 메모

---

## 마감 루틴 (하루 끝)

1. **주요 결정사항 기록**
   - 각 프로젝트 `notes.md`에 오늘의 주요 결정, 발견사항, 다음 액션 기록
   - 형식: `## YYYY-MM-DD\n- 결정사항\n- 다음 액션`

2. **CHANGELOG 업데이트**
   - 중요한 변경이 있었던 프로젝트의 `CHANGELOG.md`에 한 줄 요약 추가

3. **TODO 업데이트**
   - 완료된 항목 체크, 새 항목 추가

4. **로그 정리**
   - 중요한 AI 대화나 실행 결과는 `06_Logs/` 해당 폴더에 저장

---

## 주간 루틴

- 매주 월요일: 각 프로젝트 `TODO.md` 검토 및 우선순위 재조정
- 매주 금요일: 완료된 작업 `CHANGELOG.md`에 정리, 다음 주 계획 수립
- 월 1회: `02_KnowledgeBase/` 자료 정리 및 불필요한 파일 아카이브

---

## 파일명 규칙

| 구분 | 형식 | 예시 |
|------|------|------|
| 날짜 포함 | `YYYYMMDD_내용.확장자` | `20260527_회의록.md` |
| 버전 포함 | `파일명_v숫자.확장자` | `proposal_v3.docx` |
| 수정본 | `파일명_edit.확장자` | `report_edit.md` |
| 백업 | `파일명_backup_날짜.확장자` | `data_backup_20260527.csv` |
