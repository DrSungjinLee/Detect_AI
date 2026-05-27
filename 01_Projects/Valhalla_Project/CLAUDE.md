# CLAUDE.md — Claude Code 작업 규칙 (Valhalla Project)

---

## 1. 분석 시작 원칙

- 코드와 문서를 분석할 때 **먼저 전체 구조를 요약**한다.
- 디렉토리 트리, 주요 파일, 기술 스택, 진입점을 파악한다.

## 2. 계획 우선

- **큰 수정 전에 반드시 변경 계획을 제시**하고 사용자 승인을 받는다.

## 3. 명령어 안전 규칙

- 다음 명령어는 **절대 자동 실행 금지**:
  - `rm`, `del`, `rmdir /s`, `Remove-Item -Recurse -Force`
  - `git reset --hard`, `git clean -fd`, `git push --force`
  - `DROP TABLE`, `DELETE FROM` (WHERE 없는 경우)

## 4. 파일 수정 원칙

- 파일을 수정할 때는 **왜 수정하는지** 먼저 설명한다.

## 5. Python 프로젝트 규칙

- `requirements.txt` 또는 `pyproject.toml` 존재 여부를 먼저 확인한다.

## 6. 실험 코드 재현성

- 실험 코드에는 랜덤 시드, 환경, 입력/출력 경로를 기록한다.

## 7. 의료 AI 코드 (해당 시)

- 데이터 누수 가능성을 항상 점검한다.
- train/val/test 세트는 환자 단위로 분리한다.
