# 99_Secrets — 보안 정보 관리

## ⚠️ 경고: 이 폴더에 실제 비밀정보를 넣지 마라

이 폴더는 **예시 파일과 정책 문서만** 포함한다.  
실제 API 키, 비밀번호, 토큰은 `.env` 파일로 관리하며 Git에 절대 커밋하지 않는다.

## 하위 폴더 및 파일

| 항목 | 용도 |
|------|------|
| `env_examples/.env.example` | 환경변수 키 이름 예시 (값은 placeholder) |
| `api_keys_template.md` | API 키 발급처 및 관리 방법 안내 |
| `security_policy.md` | 이 워크스페이스의 보안 정책 |
| `DO_NOT_UPLOAD/` | 실제 .env 파일을 여기에 보관 (Git 제외됨) |

## 넣어야 할 파일
- `.env.example` (placeholder만 포함, 실제 값 없음)
- 보안 정책 문서
- API 키 관리 절차 문서

## 절대 넣으면 안 되는 파일
- 실제 API 키, 비밀번호, 토큰이 포함된 파일
- 환자정보, 개인정보
- 병원 내부 계정 정보
- 클라우드 서비스 자격증명 (AWS, GCP, Azure 등)

## Git 설정 확인
`.gitignore`에 다음이 포함되어 있는지 확인:
```
99_Secrets/*
!99_Secrets/env_examples/
!99_Secrets/*.md
```
