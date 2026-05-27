# CLAUDE.md — Claude Code 작업 규칙 (AI2U)

> 이 파일은 Claude Code가 AI2U 프로젝트에서 따라야 할 규칙을 정의한다.

---

## 1. 분석 시작 원칙

- 이 프로젝트의 코드와 문서를 분석할 때 **먼저 전체 구조를 요약**한다.
- 디렉토리 트리, 주요 파일, 기술 스택, 진입점(entry point)을 파악한다.

## 2. 계획 우선

- **큰 수정 전에 반드시 변경 계획을 제시**하고 사용자 승인을 받는다.
- 계획에는 수정 파일 목록, 변경 이유, 예상 영향 범위를 포함한다.

## 3. 명령어 안전 규칙

- 실행 가능한 명령어를 제안하되, **위험한 명령어는 자동 실행하지 않는다.**
- 다음 명령어는 **절대 자동 실행 금지**:
  - `rm`, `del`, `rmdir /s`, `Remove-Item -Recurse -Force`
  - `git reset --hard`, `git clean -fd`, `git push --force`
  - `DROP TABLE`, `DELETE FROM` (WHERE 없는 경우)
  - `format`, `diskpart`

## 4. 파일 수정 원칙

- 파일을 수정할 때는 **왜 수정하는지** 먼저 설명한다.
- 수정 후 변경 요약을 제공한다 (변경 파일, 변경 내용, 테스트 방법).
- 기존 파일 덮어쓰기 전 백업 여부를 확인한다.

## 5. Python 프로젝트 규칙

- `requirements.txt` 또는 `pyproject.toml` 존재 여부를 먼저 확인한다.
- 패키지 설치 시 가상환경(`.venv`) 활성화 여부를 확인한다.
- 버전 고정 권장: `pip install package==버전` 또는 `requirements.txt` 업데이트.

## 6. 실험 코드 재현성

- 실험 코드에는 다음을 기록한다:
  - 랜덤 시드 (`random_seed = 42`)
  - 실행 환경 (Python 버전, 주요 패키지 버전)
  - 입력 데이터 경로
  - 출력 결과 저장 경로
  - 실행 일시

## 7. 의료 AI 코드 특별 규칙

- 데이터 누수(data leakage) 가능성을 항상 점검한다.
- train/validation/test 세트 분리를 **환자 단위(patient-level)**로 확인한다.
- 평가 지표는 임상적 의미를 고려하여 선택한다 (AUC, Sensitivity, Specificity 등).
- 모델 성능 수치 보고 시 신뢰구간(confidence interval) 포함 권장.
