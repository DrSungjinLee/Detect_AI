# CLAUDE.md — Claude Code 작업 규칙 (Cell Image AI)

---

## 1. 분석 시작 원칙

- 코드와 문서를 분석할 때 **먼저 전체 구조를 요약**한다.
- 데이터 파이프라인, 모델 학습, 평가 스크립트를 구분하여 설명한다.

## 2. 계획 우선

- **큰 수정 전에 반드시 변경 계획을 제시**하고 사용자 승인을 받는다.

## 3. 명령어 안전 규칙

- `rm`, `del`, `git reset --hard`, `git clean -fd` — 절대 자동 실행 금지.
- 데이터 폴더 삭제 명령은 특히 주의 (복구 불가).

## 4. Python 프로젝트 규칙

- `requirements.txt` 또는 `environment.yml` 존재 여부 먼저 확인.
- PyTorch / TensorFlow / scikit-learn 버전 고정 권장.
- Jupyter Notebook 사용 시 실행 순서 의존성 주의.

## 5. 실험 코드 재현성

- 각 실험 실행 시 기록 필수:
  - 랜덤 시드 (`torch.manual_seed`, `np.random.seed`)
  - 데이터셋 버전 및 분할 파일 경로
  - 모델 아키텍처 및 하이퍼파라미터
  - 실행 환경 (`pip freeze > requirements_run.txt`)
  - 결과 저장 경로

## 6. 의료 AI 코드 특별 규칙

- **환자 단위 데이터 분리**: 같은 환자의 이미지가 train/val/test에 중복 포함되지 않도록 확인.
- 데이터 증강: train 세트에만 적용.
- 평가 지표: Accuracy, F1, AUC, Sensitivity, Specificity, Cohen's Kappa 포함 권장.
- 클래스 불균형 처리 방법 명시 (weighted loss, oversampling 등).
