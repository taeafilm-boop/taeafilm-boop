# 박태아 (Tae-a Park) | E-commerce Beauty Category MD

> **데이터와 AI 기술을 융합하여 뷰티 카테고리의 비즈니스 임팩트를 창출합니다.**  
> 파트너십 구축과 브랜드 소싱부터 프로세스 자동화, 프로덕트 검색 기획까지 아우르는 데이터 기반 하이브리드 MD입니다.

- **Email:** taeafilm@gmail.com
- **Instagram:** https://www.instagram.com/shingofilm
- **GitHub:** https://github.com/taeafilm-boop

---

## Tools & Tech Stack
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Google Analytics](https://img.shields.io/badge/Google_Analytics-E37400?style=for-the-badge&logo=google-analytics&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---

## Career Highlights

### 1. Python & AI(Gemini) 기반 뷰티 트렌드 리포트 및 인사이트 자동화
매일 아침 K-뷰티 주요 브랜드의 뉴스를 수집하고, AI를 활용해 단순 기사 요약을 넘어 **카테고리 MD 관점의 소싱 및 프로모션 인사이트**를 도출하는 자동화 파이프라인을 구축했습니다.

**주요 성과:**
- **타겟 데이터 수집:** Google News RSS 및 웹 크롤링을 통해 메이저 코스메틱 브랜드와 주력 상품의 실시간 트렌드 뉴스 큐레이션
- **AI 맞춤형 인사이트:** **Gemini API** 프롬프트 엔지니어링을 통해 기사별 요약 및 '단독 기획/크로스셀링' 중심의 실무 맞춤형 액션 플랜 자동 도출 (API 장애 대비 Rule-based 텍스트 마이닝 엔진 병행 구축)
- **리포팅 자동화:** 사내 뷰티 카테고리 전용 HTML 이메일 템플릿을 동적으로 렌더링하고, `imaplib`을 통해 업무용 메일 임시보관함에 데일리 브리핑 리포트 자동 적재

| Data 수집 및 전처리 | AI 분석 (Gemini API) | 메일링 자동화 (IMAP) |
| :--- | :--- | :--- |
| 타겟 코스메틱 RSS 검색 | 카테고리 MD 페르소나 프롬프트 부여 | 가독성 맞춤 HTML 렌더링 |
| 기사 본문 추출 | 상품 스펙 요약 + 소싱 전략 | IMAP 프로토콜 활용 자동화 |
| 시스템 어뷰징 텍스트 필터링 | Rule-based 키워드 매칭(Fallback) | 매일 아침 임시보관함 데일리 적재 |

<details>
<summary><b>Code Snippet — Gemini API 기반 MD 인사이트 자동 도출</b></summary>

```python
# Gemini API 프롬프트 엔지니어링 및 JSON 응답 처리 (일부 발췌)
prompt = """당신은 이커머스 뷰티 카테고리 전문 MD입니다. 아래 뉴스를 분석하여 다음을 엄격히 지켜 응답해주세요:
1) summary: 브랜드/상품명, 핵심 스펙 중심의 요약
2) insight: 뷰티 MD 관점의 실질적인 상품 소싱/단독 구성/크로스셀링 전략"""

# AI 응답을 JSON 형식으로 강제하여 HTML 카드뷰에 동적 렌더링
payload = json.dumps({
    "contents": [{"parts": [{"text": prompt}]}], 
    "generationConfig": {"responseMimeType": "application/json"}
}).encode("utf-8")

# ... (API 호출 후 응답 파싱 및 HTML 이메일 템플릿 주입)
```
</details>

---

### 2. 뷰티 AI 개인화 검색 및 추천 서비스 기획 (UX 개편안)
고객 피부 프로필 데이터와 뷰티 브랜드 AI 카탈로그를 연동하여, 단순 목적형 검색을 넘어선 **'초개인화 발견형 탐색'** 경험을 제공하는 검색 개편 전략을 기획했습니다.

**주요 기획 내용 및 기대효과:**
- **Zero-Query & 스마트 자동완성:** 검색창 터치 즉시 피부 타입 매칭 상품 노출 및 대화형 롱테일 키워드 제안
- **Single Feed 통합 피드:** 단일 스크롤 내 'AI 맞춤 상품 + 피부 일치 유저 리뷰 + 커뮤니티'를 결합해 탐색 피로도 최소화
- **대화형 AI 컨시어지:** 자연어(문장형) 피부 고민 검색 시 챗봇이 개입하여 1:1 맞춤 상담 및 크로스셀링 유도
- **상생 생태계 구축:** 고관여 고객에게 신진/롱테일 브랜드의 적합 상품을 매칭하여 협력사 마케팅 효율 제고

<br>

<a href="https://github.com/taeafilm-boop/11ST-ai-beauty-search" target="_blank">
  <img src="https://img.shields.io/badge/프로젝트_상세_보기-181717?style=for-the-badge&logo=github&logoColor=white" alt="프로젝트 상세 보기">
</a>

<br><br>

```mermaid
graph TD
    %% Input Data Section
    subgraph INPUT [INPUT DATA 자산]
    A1[대규모 고객 정밀 피부 프로필<br/>타입/고민/톤] -->|데이터 연동| C(GEO 추천/검색 엔진)
    A2[주요 브랜드 AI 카탈로그<br/>정형/비정형 속성/성분] -->|데이터 연동| C
    end

    %% Process Section (Mobile UI)
    subgraph PROCESS [PROCESS: 모바일 검색창 UX 혁신]
    C -->|Zero-Query| D1[① 맞춤형 퀵보드<br/>피부 매칭 상품 자동 노출]
    C -->|스마트 자동완성| D2[② 대화형 맞춤 검색어<br/>고민기반 가이드 & Q&A]
    C -->|Single Feed| D3[③ 통합 검색 결과<br/>상품 + 유저 리뷰 + 커뮤니티]
    C -->|자연어 검색| D4[④ AI 컨시어지 서비스<br/>1:1 상담 및 크로스셀링]
    end

    %% Output Value Section
    subgraph OUTPUT [OUTPUT: 비즈니스 가치 창출]
    D1 & D2 & D3 & D4 --> E1[고객 Value]
    D1 & D2 & D3 & D4 --> E2[플랫폼 Value]
    D1 & D2 & D3 & D4 --> E3[셀러/브랜드 Value]

    E1 -->|효과| F1[탐색 피로도 감소<br/>쇼핑 신뢰도 상승]
    E2 -->|효과| F2[전환율 CVR 상승<br/>체류 시간 DT 증가]
    E3 -->|효과| F3[롱테일 상품 육성<br/>마케팅 ROI 극대화]

    F1 & F2 & F3 -->|최종 목표| G(초개인화 뷰티 솔루션 플랫폼화)
    end

    %% Styling
    classDef input fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef process fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef goal fill:#fce4ec,stroke:#c2185b,stroke-width:2px,stroke-dasharray: 5 5;

    class A1,A2 input;
    class D1,D2,D3,D4 process;
    class E1,E2,E3,F1,F2,F3 output;
    class G goal;
```

---

### 3. Python 기반 타 채널 실시간 트렌드 모니터링 자동화
주요 H&B 채널의 인기 상품 순위, 리뷰 증감, 가격 변동을 **Python 웹 크롤러**로 100% 자동화하여 기획전 소싱에 즉각 반영할 수 있는 체계를 구축했습니다.

**주요 성과:**
- **데이터 수집:** Playwright로 카테고리 베스트 상품 리뷰 수 및 프로모션 현황 실시간 추출
- **이벤트 감지:** 전일 대비 순위 등락, 리뷰 급증, 가격 인하를 분석해 **Slack으로 실시간 알림 전송**
- **데이터 파이프라인:** Google Sheets API 자동 적재를 통한 전 팀원 공유용 **실시간 대시보드** 구축

<br>

<a href="https://github.com/taeafilm-boop/oliveyoung-monitor" target="_blank">
  <img src="https://img.shields.io/badge/프로젝트_상세_보기-181717?style=for-the-badge&logo=github&logoColor=white" alt="프로젝트 상세 보기">
</a>

<br><br>

> **[H&B 채널 모니터링] 금일 멘즈케어 급상승 TOP 5 감지 알림**
> 
> **1위. 라운드랩 포맨 자작나무 수분크림** (4계단 상승)
> 리뷰: 1,250개 (+120개 급증) | 24,000원
> 
> **2위. 오브제 내추럴 커버 파운데이션** (변동 없음)
> 리뷰: 3,420개 (+45개) | **이벤트 감지:** 증정 프로모션 추가
> 
> **3위. 다슈 포맨 프리미엄 메가 홀드 왁스** (8계단 상승)
> **가격 인하 감지:** 15,000원 -> 11,500원 (-23%)
> 
> **4위. 아이디얼포맨 퍼펙트 올인원 밀크** (1계단 하락)
> 리뷰: 5,100개 (+12개) | 28,000원
> 
> **5위. 비레디 트루 톤 로션** (신규 진입)
> **이벤트 감지:** 신규 기획전 런칭 및 10% 쿠폰 발급

```mermaid
flowchart LR
    A[H&B TOP 데이터<br/>Playwright 수집] --> B{Python 전일 비교<br/>이벤트 자동 감지}
    B --> C[(Google Sheets<br/>자동 적재)]
    C --> D[Slack 알림 기반<br/>즉각 기획전 반영]
    
    style B fill:#8338EC,stroke:#fff,color:#fff,stroke-width:2px
    style C fill:#38B000,stroke:#fff,color:#fff,stroke-width:2px
    style D fill:#FF006E,stroke:#fff,color:#fff,stroke-width:2px
    style A fill:#FFBE0B,stroke:#333,color:#333,stroke-width:2px
```

<details>
<summary><b>Code Snippet — 웹 크롤링 & 자동 적재 Python</b></summary>

```python
# 베스트 상품 리스트 -> 전일 데이터 비교 -> 구글시트 자동 적재
import re, datetime, os
import gspread
from playwright.sync_api import sync_playwright
from bs4 import BeautifulSoup

def compare_with_previous(data, previous_lookup):
    results = []
    for r in data:
        key = f"{r['brand']}::{r['name']}"
        today_reviews  = int(r["reviews"]) if r["reviews"] else 0
        today_discount = int(r["discount"]) if r["discount"] else 0

        if key in previous_lookup:
            prev = previous_lookup[key]
            rank_change   = prev["rank"] - r["rank"]
            review_inc    = today_reviews - prev["reviews"]
            review_growth = round((review_inc / prev["reviews"]) * 100, 1) if prev["reviews"] > 0 else 0
            price_change  = today_discount - prev["discount"]
            # ... (이벤트 분석 및 Slack 메시지 포맷팅 로직)
```
*(GitHub Repository 내 소스 코드 참조)*
</details>

---

### 4. 데이터(SQL) 및 CRM(Braze) 기반 개인화 마케팅
매스 프로모션을 넘어 **SQL 세그먼트 추출과 Braze CRM**을 결합하여 대규모 타겟 맞춤형 마케팅 캠페인을 실행했습니다.

**주요 성과:**
- **맞춤형 푸시:** 연령 및 피부타입별 큐레이션 상품 제안과 전용 쿠폰 자동 적용 연계 -> **대조군 대비 구매 전환율 대폭 개선 (2.6배)**
- **인앱 메시지(IAM):** 유저 여정 기반 마이페이지 접속 시 특정 팝업 노출 -> **쿠폰 사용률 증대 및 최종 구매 유도**

```mermaid
flowchart LR
    A[(SQL 타겟 추출<br/>대규모 그룹)] --> B[Braze CRM 캠페인]
    B --> C[앱 푸시 + 쿠폰 자동 적용]
    B --> D[마이페이지 IAM 노출]
    C & D --> E{성과 측정}
    E -->|대조군| F[일반 전환율]
    E -->|개인화 그룹| G[전환율 2.6배 향상]
    
    style G fill:#FF006E,stroke:#fff,stroke-width:3px,color:#fff
    style F fill:#E0E0E0,stroke:#999,color:#333
    style B fill:#3A86FF,stroke:#fff,color:#fff,stroke-width:2px
    style A fill:#E0FBFC,stroke:#3A86FF,color:#333,stroke-width:2px
```

---

### 5. 사내 MD 대상 AI 마스터클래스 기획 및 리딩
반복 업무를 줄이고 기획, 소싱, 협상에 집중할 수 있도록 사내 MD 대상 AI 실전 가이드를 직접 기획하고 리딩했습니다.

**주요 성과:**
- **Claude Vibe Coding**을 활용해 부서 전용 **수수료 및 마진 계산기**를 자체 개발하여 엑셀 수작업 제거
- **Notion, Gmail, Slack API**를 연동하여 경쟁사 모니터링과 셀러 커뮤니케이션 파이프라인 자동화
- 사내 MD 대상 교육 세션 리딩 및 자동화 가이드 문서 배포

**[사내 MD를 위한 AI 생산성 마스터클래스 웹 문서 보러가기](./11st_md_ai_masterclass.html)**

```mermaid
flowchart LR
    A1([SNS 수동 확인]) --> A2([엑셀 수기 정리])
    A2 --> A3([수동 알림 공유])
    A3 -.->|AI 도입<br/>업무 효율화| B1{{Claude AI Engine}}
    B1 -->|Vibe Coding| B2([마진 계산기 자동화])
    B1 -->|API 연동| B3([트렌드 Slack 자동 알림])
    
    style A1 fill:#FFDFD3,stroke:#FFB1B1,stroke-width:2px,color:#333
    style A2 fill:#FFDFD3,stroke:#FFB1B1,stroke-width:2px,color:#333
    style A3 fill:#FFDFD3,stroke:#FFB1B1,stroke-width:2px,color:#333
    style B1 fill:#FFF6B0,stroke:#F4D03F,stroke-width:3px,color:#333
    style B2 fill:#D5E8D4,stroke:#A3C4BC,stroke-width:2px,color:#333
    style B3 fill:#D5E8D4,stroke:#A3C4BC,stroke-width:2px,color:#333
```

---

### 6. 카테고리 멘즈케어 모니터링 및 전략 소싱
남성 뷰티 카테고리 랭킹과 실시간 트렌드를 데일리 모니터링하며 **1030 남성 타겟**의 니즈를 파악하고, 단독 소싱 전략을 수립했습니다.

**주요 성과:**
| 카테고리 | 주요 브랜드 | 기획 및 성과 |
|---|---|---|
| 맨즈 메이크업/선케어 | 오브제, 비레디 | 내추럴 커버 로션, 톤업 선스틱 단독 프로모션 기획 -> **전년 대비 카테고리 고속 성장** |
| 기능성 올인원 스킨케어 | 아이디얼포맨, 토리든 포맨 | 영캐주얼 타겟 브랜드 기획전 편성 -> **브랜드별 거래액 볼륨 확대 선순환** |
| 헤어/바디 퀵 그루밍 | 다슈, 우르오스 | 재구매 사이클 분석 및 정기 행사 매칭 -> **안정적인 대규모 베이스 거래액 확보** |

```mermaid
flowchart TD
    subgraph Trend["멘즈케어 트렌드 모니터링"]
        A[스킨/바디<br/>기능성 올인원·샴푸]
        B[맨즈 메이크업<br/>커버 로션·톤업]
        C[헤어 스타일링<br/>웨트 컬크림·왁스]
    end
    
    A -->|수분/진정 수요| D[스킨케어 브랜드<br/>단독 기획전]
    B -->|자연스러운 커버| E[메이크업 브랜드<br/>브랜드 위크]
    C -->|쉬운 그루밍| F[헤어/바디 브랜드<br/>묶음 프로모션]
    
    D & E & F --> G([플랫폼 남성 고객<br/>LTV 극대화])
    
    style G fill:#E37400,stroke:#fff,color:#fff,stroke-width:4px
    style A fill:#4479A1,stroke:#fff,color:#fff
    style B fill:#4A154B,stroke:#fff,color:#fff
    style C fill:#D97757,stroke:#fff,color:#fff
    style D fill:#D5E8D4,stroke:#333,color:#333
    style E fill:#D5E8D4,stroke:#333,color:#333
    style F fill:#D5E8D4,stroke:#333,color:#333
```

---

### 7. 뷰티 물류 서비스 고도화 및 글로벌 채널(역직구) 확장
빠른 배송 인프라 확충으로 구매 전환율을 높이고, K-뷰티 해외 수요에 맞춰 **징동닷컴(JD.com)** 연계 글로벌 프로모션을 기획했습니다.

**주요 성과:**
- **빠른 배송 인프라:** 3PL 물류 제휴 기반 수백여 개 SKU 익일 배송 연동 -> **참여 셀러군 상시 매출 비중 확대**
- **글로벌 역직구:** K-뷰티 글로벌관 오픈, 주요 브랜드 입점 및 광군제 연계 메가세일 진행 -> **안정적인 글로벌 신규 수익 구조 세팅**

```mermaid
flowchart TD
    subgraph Domestic["국내 배송 차별화"]
        L1[물류 제휴] --> L2[당일/익일 배송 다수 SKU 연동]
        L2 --> L3[상시 매출 성장]
    end

    subgraph Global["글로벌 역직구 — JD.com"]
        G1[K-뷰티 글로벌관 오픈] --> G2{글로벌 API Data Pipeline}
        G2 <-->|광군제 메가세일| G3[주요 브랜드 입점]
        G3 --> G4[신규 수익 구조 안착]
    end
    
    style L3 fill:#3A86FF,stroke:#fff,color:#fff,stroke-width:2px
    style G4 fill:#FF006E,stroke:#fff,color:#fff,stroke-width:2px
    style L1 fill:#E0FBFC,stroke:#3A86FF,color:#333,stroke-width:2px
    style L2 fill:#E0FBFC,stroke:#3A86FF,color:#333,stroke-width:2px
    style G1 fill:#FFE5EC,stroke:#FF006E,color:#333,stroke-width:2px
    style G2 fill:#FFE5EC,stroke:#FF006E,color:#333,stroke-width:2px
    style G3 fill:#FFE5EC,stroke:#FF006E,color:#333,stroke-width:2px
```

---

### 8. 타겟 맞춤형 라이브 커머스 기획 및 운영
모바일 쇼핑 트렌드에 발맞춰 타겟 고객의 시선을 끌고 즉각적인 구매 전환을 유도하는 맞춤형 라이브 커머스를 기획했습니다.

**주요 성과:**
- **브랜드 협업 라이브:** 주요 뷰티 브랜드와 정기 라이브 방송 진행 -> **방송당 목표 매출 초과 달성 및 유입 증대**
- **세일즈 선순환 구조 구축:** 방송 중 반응이 좋았던 혜택(한정 세트, 묶음 할인 등)을 일반 기획전 상품 구성으로 연계하여 지속적인 매출 시너지 창출

```mermaid
journey
    title 플랫폼 X 뷰티 브랜드 라이브 커머스 고객 여정
    section 유입 및 기대감
      타겟 푸시 발송 및 클릭: 5: 타겟 고객
      사전 티저 페이지 오픈: 4: MD·마케팅
    section 라이브 방송
      실시간 방송 시청 및 소통: 5: 고객, 브랜드
      한정 세트 즉시 결제: 5: 고객
    section 사후 관리 및 재구매
      앵콜 기획전 및 혜택 연계: 4: MD
      멤버십 및 재구매 사이클 안착: 5: 고객
```
