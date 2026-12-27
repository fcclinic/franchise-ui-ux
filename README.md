# 프랜차이즈메이트 (Franchise Mate) — AI 기반 UI/UX 디자인 시안

가맹본부 정보공개서 및 정기변경 등록 현황을 모바일에서 한눈에 관리하는 B2B SaaS 서비스 **프랜차이즈메이트**의 AI 기반 UI/UX 시안 및 프로토타입 프로젝트입니다.

## 🔗 Figma 프로토타입 링크
- **Figma 보기 링크:** [https://www.figma.com/design/ue5gpppnnjN8fvIBrgwRjy/%EC%A0%9C%EB%AA%A9-%EC%97%86%EC%9D%8C?node-id=0-1&t=TXBwjJFFhG59HzWP-1] *(Anyone with the link / Can view 설정 완료)*
- **화면 흐름:** `화면 1 (메인 대시보드)` → `화면 2 (정보공개서·브랜드 목록)` → `화면 3 (정기변경 체크리스트 상세)`

## 🛠 사용한 도구
- **이미지 생성 AI:** Gemini (및 ChatGPT 비교 테스트)
- **후가공 및 프로토타입 제작:** Figma (깨진 텍스트 보정, 프레임 배치, Hotspot 화면 전환 연결)
- **문서화 및 버전 관리:** GitHub, Markdown

## 📂 폴더 구조
```text
.
├── README.md                  # 프로젝트 소개, Figma 링크, 사용 도구
├── 작업로그.md                # 프롬프트 초안→수정→최종 개선 과정 기록
├── 코랩세션리포트.md          # 조원들과 진행한 코랩 세션 리포트
├── ui/
│   ├── 화면1_메인.png         # 메인 대시보드 (정기변경 진행률, D-day, 요약 지표)
│   ├── 화면2_목록.png         # 정보공개서·브랜드 목록 (검색, 상태 필터, 카드 리스트)
│   └── 화면3_상세.png         # 정기변경 체크리스트 상세 (서류 현황, 담당자 메모, 보완 요청)
└── figma/
    └── 화면흐름_Hotspot.png   # Figma 화면 전환 흐름 및 Hotspot 연결 캡처
