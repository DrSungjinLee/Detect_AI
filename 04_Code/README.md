# 04_Code — 코드 저장소

## 목적
모든 프로젝트의 코드 파일을 언어 및 플랫폼별로 구조화하여 보관하는 폴더.

## 하위 폴더

| 폴더 | 용도 |
|------|------|
| `Python/` | Python 스크립트, 노트북, 라이브러리 |
| `Web/` | HTML/CSS/JS, React, Next.js 등 웹 프론트엔드/백엔드 |
| `AI_Agents/` | AI 에이전트 코드 (Claude SDK, LangChain 등) |
| `n8n_Workflows/` | n8n 워크플로우 JSON 백업 |
| `Dify_Apps/` | Dify 앱 설정, YAML, 프롬프트 파일 |

## 넣어야 할 파일
- 실행 가능한 코드 파일
- `requirements.txt`, `pyproject.toml`, `package.json` 등 의존성 파일
- 각 하위 폴더의 README 및 사용 방법 문서

## 넣으면 안 되는 파일
- API 키, 비밀번호가 하드코딩된 파일
- 학습 데이터, 대용량 모델 가중치 파일
- `.env` 파일 (→ 99_Secrets/env_examples/.env.example 사용)
- `__pycache__/`, `node_modules/`, `.venv/` (자동 생성 폴더)

## 코드 작업 원칙
- 새 기능 개발: 별도 브랜치 사용
- 실험 코드: seed, 환경, 입력/출력 경로를 코드 상단에 주석으로 기록
- 의료 AI: 데이터 누수 방지, train/val/test 환자 단위 분리 확인
