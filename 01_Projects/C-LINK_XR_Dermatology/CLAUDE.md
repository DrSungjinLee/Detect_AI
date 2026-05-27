# CLAUDE.md — Claude Code 작업 규칙 (C-LINK XR Dermatology)

> 이 파일은 Claude Code가 C-LINK XR Dermatology 프로젝트에서 따라야 할 규칙을 정의한다.

---

## 1. 분석 시작 원칙

- 이 프로젝트의 코드와 문서를 분석할 때 **먼저 전체 구조를 요약**한다.
- XR 인터페이스, AI 모델, 백엔드 API 각 레이어를 구분하여 설명한다.

## 2. 계획 우선

- **큰 수정 전에 반드시 변경 계획을 제시**하고 사용자 승인을 받는다.
- 임상 관련 코드(진단 로직, 환자 데이터 처리)는 특히 신중하게 접근한다.

## 3. 명령어 안전 규칙

- 다음 명령어는 **절대 자동 실행 금지**:
  - `rm`, `del`, `rmdir /s`, `Remove-Item -Recurse -Force`
  - `git reset --hard`, `git clean -fd`, `git push --force`
  - 환자 데이터 관련 `DELETE`, `DROP` 쿼리

## 4. 파일 수정 원칙

- 파일을 수정할 때는 **왜 수정하는지** 먼저 설명한다.
- 의료 AI 관련 코드 수정 시 임상적 영향을 명시한다.

## 5. Python 프로젝트 규칙

- `requirements.txt` 또는 `pyproject.toml` 존재 여부를 먼저 확인한다.
- 의료 이미지 처리 라이브러리(pydicom, nibabel, PIL 등) 버전 고정 권장.

## 6. 실험 코드 재현성

- 피부 병변 분류 실험 코드에는 다음을 기록한다:
  - 랜덤 시드, 데이터셋 버전, 모델 아키텍처
  - 입력 이미지 전처리 파라미터
  - 평가 데이터셋 분리 방법 (환자 단위 분리 필수)

## 7. 의료 AI 코드 특별 규칙

- **피부 병변 이미지는 환자 단위로 train/val/test 분리** (이미지 단위 분리 금지)
- 데이터 증강(augmentation) 적용 범위: train에만 적용, val/test는 원본 사용
- 모델 성능 보고 시: AUC, Sensitivity, Specificity, PPV, NPV 포함 권장
- XR 인터페이스와 AI 모델의 결합 시: 지연시간(latency) 영향 고려
