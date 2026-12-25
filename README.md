# 박태아 · Tae-a Park

> **12년차 뷰티/이커머스 MD · Growth PM** — 데이터 분석과 AI 자동화로 직접 서비스를 만드는 빌더

이커머스 뷰티 카테고리 MD로 12년 넘게 일하며, 브랜드 소싱·기획전·프로모션·CRM 캠페인 같은 카테고리 전략과
**Python·SQL·AI 자동화**를 결합해 왔습니다. 직접 크롤러와 리포트 파이프라인을 만들고,
아이디어를 브라우저에서 바로 동작하는 인터랙티브 웹 앱으로 구현합니다.

---

## 🛠 Core Stack

| 영역 | 역량 · 기술 |
| :--- | :--- |
| 도메인 | E-commerce Beauty MD · Category Strategy · Growth PM · Sourcing & Partnership |
| 데이터 | SQL · Python (수집/가공/분석) · Tableau · ADsP · SQLD |
| 마케팅 | Braze CRM · 개인화 캠페인 · 퍼포먼스 분석 |
| 빌드 | 인터랙티브 웹 앱 (HTML/CSS/JS) · Flask · AI 자동화 파이프라인 |

---

## ⭐ Featured Project

### 🧴 뷰티파인더 (Beauty Finder) · 11ST AI Beauty Search — PO 대표 사례

**26만 명 고객의 피부 타입 정보(타입 · 고민 · 톤)** 를 기반으로, 모바일 **검색 화면 상단**에서
`내 피부에 맞는 상품`을 바로 탐색하는 개인화 탐색 서비스입니다.
전성분 데이터를 **AI 크롤링으로 수집·속성화(성분 · 효능 · 효과)** 하고 **28개 브랜드 AI 카탈로그**와 연동해,
검색어를 넣기 전(Zero-Query)부터 피부 타입별 상품을 매칭합니다.

* **Problem** — 목적형 키워드 검색의 탐색 피로, 피부 타입 · 고민 불일치로 인한 이탈과 구매 실패 우려
* **Solution** — Zero-Query 맞춤 퀵보드 → 스마트 대화형 자동완성 → 단일 피드 통합 결과 → AI 컨시어지
* **Role** — 상품 데이터 수집 · 속성 체계 설계, 피부 타입별 매칭 기준 수립, 서비스 기획 · 오픈 · 운영
* **Outcome** — **일평균 약 2,000명 이용**, **뷰티 상품 탐색 체류시간 2배 이상 증가**
* **Next Hypothesis** — 통제된 A/B 테스트 · 증분 검증 설계, 리뷰 피부 일치도 필터, 롱테일 · 인디 브랜드 노출 공정성 지표

> 📦 저장소 [`11ST-ai-beauty-search`](https://github.com/taeafilm-boop/11ST-ai-beauty-search) — [PO 케이스 스터디](https://github.com/taeafilm-boop/11ST-ai-beauty-search/blob/main/docs/beauty-finder-po-case-study.md) · [서비스 제안서 전문](https://github.com/taeafilm-boop/11ST-ai-beauty-search#readme)

---

### 🛋️ 내 집 가구 배치 시뮬레이터 · Home Layout Simulator

평형 도면을 고르거나 **내 집 평면도 사진을 올려서**, 가구를 **실제 크기(cm) 1:1**로 배치하고
**2D/3D**로 확인하는 인터랙티브 웹 앱. 설치·서버 없이 `index.html` 하나로 동작하며, 사용자 반응이 가장 좋았던 대표작입니다.

* 평형 프리셋(원룸·투룸·쓰리룸) + 직접 입력(cm) + 평면도 사진 위 배치
* 드래그·핀치 확대·**자석 스냅**, 회전·복제·1cm/5cm 미세 이동
* 실시간 여유 치수선과 **벽·문·겹침 자동 경고**, 2D ↔ CSS 3D 뷰 전환
* 가구 사진 오버레이, 배치 저장·복사·초기화 (브라우저 저장소 전용, 서버 전송 없음)
* 단일 HTML · Vanilla JS · 외부 라이브러리·빌드 없음

> 📦 저장소 `home-layout-simulator` — 공개 준비 완료 (저장소 공개 후 링크 연결)

---

## 📁 Projects

| 프로젝트 | 설명 | 스택 |
| :--- | :--- | :--- |
| [**11ST AI Beauty Search — 뷰티파인더 (Beauty Finder)**](https://github.com/taeafilm-boop/11ST-ai-beauty-search) | **PO 대표 사례** — 26만 고객 피부타입 기반 검색 상단 개인화 탐색 · 전성분 AI 속성화 · 일평균 2,000명 / 체류시간 2배↑ ([케이스 스터디](https://github.com/taeafilm-boop/11ST-ai-beauty-search/blob/main/docs/beauty-finder-po-case-study.md)) | 기획 · UX · 데이터 · Mermaid |
| **Global Beauty 3PL API Case Study** | 해외뷰티 플랫폼 3PL · 해외역직구 상품·주문 연동 — 카탈로그·가격·재고 동기화부터 주문·통관·3PL 출고·CS 예외까지 아키텍처와 PO 체크리스트 | 기획 · 아키텍처 · Mermaid |
| **Last Mile Quick Beauty Case Study** | 라스트마일 퀵뷰티 서비스 기획 케이스 스터디 — 문제 정의 · 주문 UX · 파트너·물류 연동 구조 · KPI · A/B 검증 가설 | 기획 · UX · KPI · Mermaid |
| [**Beauty MD Report**](https://github.com/taeafilm-boop/beauty-md-report) | 매일 아침 K-뷰티 뉴스를 수집·필터링해 MD 인사이트와 HTML 리포트 초안을 Gmail에 자동 적재 (Gemini + 룰 기반 폴백) | Python · Google News RSS · Gemini API · IMAP · GitHub Actions |
| [**Olive Young Monitor**](https://github.com/taeafilm-boop/oliveyoung-monitor) | H&B 채널 베스트 TOP10·리뷰 수·프로모션을 Playwright로 수집, 전일 대비 변동 이벤트를 감지해 Google Sheets·메일 초안으로 자동화 | Python · Playwright · BeautifulSoup · Google Sheets API · GitHub Actions |
| **Commerce Trend Monitor** | 6대 몰(11번가·G마켓·무신사·지그재그·에이블리·올리브영) 뷰티 랭킹 인사이트 + 공개 소스 5곳을 실시간 확인하는 1020 메타 트렌드 모니터 | HTML · Vanilla JS · Flask · requests |
| **Gamification Fortune Apps** | 조선 타로 마스터 · 도사 고양이 관상손금 리더기 · 쉬운 만세력 & 사주 해설 · 쉬운 이름 오행풀이 · 나만의 AI 연인 시뮬레이터 Lite | HTML · CSS · Vanilla JS · Web Audio |

> 📦 `commerce-trend-monitor`, `gamification-fortune-apps`, `global-beauty-3pl-api-case-study`, `last-mile-quick-beauty-case-study` — 공개 준비 완료 (저장소 공개 후 링크 연결)

---

## 💡 What I Do

* **카테고리 전략** — 뷰티/헬스 카테고리 리드·Growth PM으로 스킨케어·남성화장품·클렌징·선케어 총괄
* **데이터 자동화** — 뉴스·랭킹·리뷰 모니터링 파이프라인을 직접 구축해 반복 업무를 줄이고 의사결정 속도를 높임
* **프로덕트 빌딩** — 기획에서 끝내지 않고, 브라우저에서 바로 쓸 수 있는 인터랙티브 웹 앱으로 직접 구현
* **AI 활용** — LLM 프롬프트 설계와 룰 기반 폴백을 조합해 끊기지 않는 자동화 워크플로 설계

---

<sub>© 박태아 · Tae-a Park</sub>
