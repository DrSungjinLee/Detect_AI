# Project Registry — 프로젝트 현황 레지스트리

> 마지막 업데이트: 2026-05-27
> 이 파일은 `01_Projects/` 하위 모든 프로젝트의 현황을 한눈에 파악하기 위한 인덱스다.
> 새 프로젝트 추가 또는 상태 변경 시 이 파일을 함께 업데이트한다.

---

## 활성 프로젝트

| # | 프로젝트명 | 분야 | 상태 | 시작일 | 마감일 | 담당자 | 폴더 경로 |
|---|-----------|------|------|--------|--------|--------|----------|
| 1 | AI2U | Biomedical AI / 플랫폼 | 진행 중 | - | - | - | `01_Projects/AI2U/` |
| 2 | C-LINK XR Dermatology | XR 원격진료 / 피부과 AI | 진행 중 | - | - | - | `01_Projects/C-LINK_XR_Dermatology/` |
| 3 | Rapago DDI App | 약물상호작용(DDI) 앱 | 진행 중 | - | - | - | `01_Projects/Rapago_DDI_App/` |
| 4 | Cell Image AI | 세포 이미지 분석 / 병리 AI | 진행 중 | - | - | - | `01_Projects/Cell_Image_AI/` |
| 5 | Valhalla Project | (정의 예정) | 기획 중 | - | - | - | `01_Projects/Valhalla_Project/` |
| 6 | General R&D Proposals | R&D 과제 제안서 | 진행 중 | - | - | - | `01_Projects/General_RnD_Proposals/` |

---

## 상태 정의

| 상태 | 설명 |
|------|------|
| 기획 중 | 목표와 범위를 논의 중 |
| 진행 중 | 실제 작업이 진행되고 있음 |
| 검토 중 | 산출물 검토 또는 심사 대기 |
| 완료 | 목표 달성, 산출물 제출 완료 |
| 보류 | 외부 요인으로 일시 중단 |

---

## 프로젝트 AI 도구 활용 현황

| 프로젝트 | Claude | Gemini | ChatGPT | n8n | Dify |
|---------|--------|--------|---------|-----|------|
| AI2U | ✅ | ✅ | ✅ | - | - |
| C-LINK XR Dermatology | ✅ | ✅ | ✅ | - | - |
| Rapago DDI App | ✅ | ✅ | ✅ | - | - |
| Cell Image AI | ✅ | ✅ | - | - | - |
| Valhalla Project | ✅ | - | ✅ | - | - |
| General R&D Proposals | ✅ | ✅ | ✅ | - | - |

> ✅ 활용 중 / - 미사용 또는 미결정

---

## 새 프로젝트 추가 방법

```powershell
# 1. _TEMPLATE 복사
Copy-Item -Path "D:\AI_Agent_Workspace\01_Projects\_TEMPLATE" `
          -Destination "D:\AI_Agent_Workspace\01_Projects\[NEW_PROJECT_NAME]" `
          -Recurse

# 2. 복사된 파일의 [PROJECT_NAME] 플레이스홀더를 실제 이름으로 교체
# 3. 이 파일(project_registry.md)에 새 프로젝트 행 추가
```

---

## 완료/보류 프로젝트 아카이브

| 프로젝트명 | 완료일 | 결과 | 비고 |
|-----------|--------|------|------|
| (없음) | | | |
