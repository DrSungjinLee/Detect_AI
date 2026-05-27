# 보안 정책 (Security Policy)

> 이 문서는 AI Agent Workspace의 보안 운영 원칙을 정의한다.

---

## 1. Git 및 버전관리

- 이 폴더(`99_Secrets/`)의 **실제 `.env` 파일은 Git에 올리지 않는다.**
- `.gitignore`에 다음 항목이 반드시 포함되어야 한다:
  ```
  .env
  .env.*
  !.env.example
  99_Secrets/*
  !99_Secrets/env_examples/
  99_Secrets/env_examples/**
  !99_Secrets/env_examples/.env.example
  !99_Secrets/*.md
  99_Secrets/DO_NOT_UPLOAD/**
  ```
- **GitHub 공개 저장소에 업로드하기 전 반드시 secrets scan을 수행한다.**
  - 도구: `git-secrets`, `truffleHog`, GitHub Secret Scanning
  - 명령 예시 (PowerShell):
    ```powershell
    # 전체 커밋 히스토리에서 민감 키워드 검색
    git log -p | Select-String -Pattern "(api_key|secret|password|token|ANTHROPIC|OPENAI|GEMINI)" -CaseSensitive:$false | Select-Object -First 50

    # 스테이징된 변경사항만 검색 (커밋 직전 필수 실행)
    git diff --cached | Select-String -Pattern "(api_key|secret|password|token)" -CaseSensitive:$false
    ```

---

## 2. 의료 및 개인정보 보호

- **환자정보, 개인정보, 병원 내부자료, 계약서, 계정정보는 외부 API로 전송하지 않는다.**
- 비식별화 체크리스트:
  - [ ] 이름, 생년월일, 주민등록번호 제거
  - [ ] 병원명 + 환자ID 조합 제거
  - [ ] DICOM 메타데이터에서 환자정보 제거 (dcm2niix, pydicom anonymize)
  - [ ] 영상 파일명에서 식별정보 제거
- 의심 시 사용자에게 확인 후 진행

---

## 3. 클라우드 동기화

- **`99_Secrets/` 폴더는 클라우드 동기화 대상에서 제외하는 것을 권장한다.**
  - Google Drive Desktop: 제외 폴더 설정
  - OneDrive: `선택적 동기화`에서 제외
  - Dropbox: 무시 목록에 추가
- `DO_NOT_UPLOAD/` 폴더는 클라우드 업로드 금지

---

## 4. API 키 관리

- 키는 환경변수(`.env`) 또는 시스템 환경변수로만 관리
- 키 유효기간: 가능하면 만료일 설정, 정기 교체 권장
- 최소 권한 원칙: 필요한 범위(scope)만 허용
- 사용하지 않는 키는 즉시 비활성화

---

## 5. 코드 보안

- SQL 쿼리는 파라미터 바인딩 사용 (SQL Injection 방지)
- 사용자 입력값은 검증 후 사용
- 의료 AI 코드: 데이터 누수 가능성 점검 (train/test 교차 오염 금지)
- 외부 라이브러리 사용 시 공식 소스에서 설치, 버전 고정

---

## 6. 위반 시 대응

| 상황 | 즉각 조치 |
|------|-----------|
| API 키 GitHub 노출 | 즉시 폐기 → 재발급 → 히스토리 정리 |
| 환자정보 외부 전송 | 전송 중단 → 관련 기관 보고 → 원인 분석 |
| 비밀번호 코드 노출 | 즉시 변경 → 접근 로그 확인 |

---

## 7. 정기 점검 (월 1회 권장)

- [ ] `.gitignore` 적용 상태 확인
- [ ] 저장소 secrets scan 실행
- [ ] 미사용 API 키 비활성화
- [ ] 의료 데이터 처리 로그 검토
