# Rapago DDI App 프로젝트

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | Rapago DDI App |
| 분야 | 약물상호작용(DDI) 검사 앱 |
| 상태 | 진행 중 |
| 시작일 | YYYY-MM-DD |
| 마감일 | YYYY-MM-DD |
| 담당자 | - |

## 프로젝트 설명

Drug-Drug Interaction(DDI, 약물상호작용) 검사를 위한 모바일/웹 애플리케이션.  
처방전 또는 복용 약물 정보를 입력하면 AI 기반으로 상호작용을 분석하고 안전 정보를 제공한다.

## 주요 기능 (예정)

- [ ] 약물 검색 및 복용 약물 목록 관리
- [ ] AI 기반 DDI 위험도 분석
- [ ] 경고 알림 및 대안 약물 제안
- [ ] 처방전 OCR 입력

## 관련 파일

| 파일 | 설명 |
|------|------|
| [AGENTS.md](AGENTS.md) | AI 에이전트 작업 규칙 |
| [CLAUDE.md](CLAUDE.md) | Claude Code 전용 규칙 |
| [GEMINI.md](GEMINI.md) | Gemini 활용 규칙 |
| [TODO.md](TODO.md) | 할 일 목록 |
| [CHANGELOG.md](CHANGELOG.md) | 변경 이력 |
| [notes.md](notes.md) | 메모 및 결정사항 |

## 규제 고려사항

- 의약품 정보 데이터베이스 출처 및 라이선스 확인 필요
- 의료기기 해당 여부 검토 (DDI 분석 결과의 의료적 책임)
- 개인정보 처리(복용 약물 정보) 동의 절차 필요
