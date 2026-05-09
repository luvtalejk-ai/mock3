# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 프로젝트 개요

**CREVO** — AI 퍼스트 보상 엔진 기반의 글로벌 크리에이터 소셜미디어 플랫폼 기획 레포지토리.

서비스 설계 문서(스펙)와 인터랙티브 Mock 사이트로 구성된 기획 전용 저장소입니다. 실제 백엔드/프론트엔드 구현 코드는 포함되지 않습니다.

---

## 저장소 구조

```
기획서/
├── CLAUDE.md                          # 이 파일
├── docs/superpowers/specs/
│   ├── 2026-05-09-reward-social-media-design.md    # 마스터 기획서 (원본)
│   └── 2026-05-09-reward-social-media-design.docx  # Word 변환본
└── mock/
    └── index.html                     # 단일 파일 인터랙티브 Mock 사이트
```

---

## Mock 사이트 실행

```bash
# 프리뷰 서버 실행 (포트 4173)
"C:\Program Files\nodejs\node.exe" "C:\Users\Angie\AppData\Roaming\npm\node_modules\serve\build\main.js" mock -p 4173 --no-clipboard
```

또는 Claude Code 내에서 `.claude/launch.json`의 `crevo-mock` 설정으로 프리뷰 시작.

브라우저에서 `http://localhost:4173` 접속.

### Mock 사이트 화면 전환

`index.html` 내부 JS 함수로 뷰를 전환합니다:
- `showView('landing')` — 랜딩 페이지
- `showView('dashboard')` — 크리에이터 대시보드
- `showView('feed')` — 팬 피드
- `scrollToSection('id')` — 랜딩 내 섹션 스크롤 (※ `scrollTo`는 예약어 충돌로 사용 금지)

---

## 기획 핵심 결정 사항

Mock이나 문서를 수정할 때 반드시 아래 설계 결정을 유지해야 합니다.

### 서비스 포지셔닝
- **타겟:** 크리에이터 중심 (팬 후원 구조 포함)
- **보상 형태:** 현금/포인트 (환전 가능한 실제 금전 보상)
- **론칭:** 글로벌 (다국어 동시 지원)
- **핵심 차별점:** AI 보상 인사이트 — YouTube·TikTok이 제공하지 않는 수익 예측·콘텐츠 갭 분석

### 복합 스코어 공식 (변경 불가)
```
복합 스코어 = (조회수 × 0.3) + (인게이지먼트 × 0.5) + (구독 전환 × 0.2)
```

### 수익 배분 원칙
| 항목 | 크리에이터 수령 | 플랫폼 보유 |
|------|---------------|------------|
| 광고 수익 | 60% | 40% |
| 팬 구독료 | 80% | 20% |
| 브랜드 딜 중개 | 90% | 10% (수수료) |

### 크리에이터 플랜 티어
| 티어 | 가격 | 핵심 기능 |
|------|------|-----------|
| Free | $0 | 기본 대시보드, 월간 리포트 |
| Pro | $19/월 | AI 수익 예측, 콘텐츠 갭 분석, 실시간 인사이트 |
| Studio | $49/월 | Pro + 브랜드 딜 우선 매칭, 전담 지원, 멀티채널 |

---

## Mock 사이트 구조 (index.html)

단일 HTML 파일에 CSS·JS 인라인 포함. 세 개의 `<div class="view">` 블록으로 구성되며 JS로 active 클래스를 토글해 화면을 전환합니다.

| View ID | 내용 |
|---------|------|
| `view-landing` | 랜딩 페이지 전체 (히어로 → KPI → 푸터) |
| `view-dashboard` | 크리에이터 대시보드 (사이드바 + 메인 콘텐츠) |
| `view-feed` | 팬 피드 (좌측 사이드바 + 피드 그리드 + 우측 위젯) |

**CSS 변수** (`--primary`, `--accent`, `--bg` 등)는 파일 상단 `:root`에 정의되어 있으며, 색상 변경 시 이 변수만 수정합니다.

---

## 문서 변환

기획서 `.md` → `.docx` 변환은 pandoc 사용:

```bash
pandoc docs/superpowers/specs/2026-05-09-reward-social-media-design.md \
  -o docs/superpowers/specs/2026-05-09-reward-social-media-design.docx \
  --from markdown --to docx -V lang:ko
```

pandoc 경로: `C:\Users\Angie\AppData\Local\Microsoft\WinGet\Packages\JohnMacFarlane.Pandoc_...\pandoc.exe`

---

## Git 원격 저장소

```
origin: https://github.com/luvtalejk-ai/-.git
branch: master
```

푸시 시 GitHub Personal Access Token(PAT) 인증 필요.

---

## 환경 참고사항

- **Node.js:** `C:\Program Files\nodejs\node.exe` (v24)
- **npm 전역 모듈:** `C:\Users\Angie\AppData\Roaming\npm\`
- **pandoc:** WinGet으로 설치됨
- **Python:** Microsoft Store 스텁 — 실제 Python 인터프리터 없음, 사용 불가
- **시각적 컴패니언:** Node.js 없이는 실행 불가 (brainstorming 스킬 의존)
