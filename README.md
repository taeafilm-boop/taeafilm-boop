# taefilm-boop

# 💄 박태아 (Tae-a Park) | Beauty Category MD
**"데이터 기반의 타겟팅과 끈질긴 파트너십으로 남성 뷰티 카테고리의 성장을 이끕니다."**

- **Email:** your-email@gmail.com
- **Phone:** 010-XXXX-XXXX
- **GitHub:** [https://github.com/taeafilm-boop](https://github.com/taeafilm-boop)

### 🛠 Tools & Tech Stack
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Google Analytics](https://img.shields.io/badge/Google_Analytics-E37400?style=for-the-badge&logo=google-analytics&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---

## 🚀 Core Projects & Competencies

### 1. 전사 MD 업무 효율화를 위한 AI 마스터클래스 리딩 (사내 프로젝트)
단순 반복 업무 비중을 50% 이하로 단축하고, '기획·소싱·협상' 등 고부가가치 업무에 집중할 수 있는 환경을 조성하기 위해 사내 MD 대상 AI 실전 가이드를 기획 및 리딩했습니다.

- **Key Results:**
  - Claude 바이브 코딩(Vibe Coding)을 활용한 부서 전용 '수수료 및 마진 계산기' 자체 개발
  - Notion, Gmail, Slack API 커넥터를 연동하여 경쟁사 모니터링 자동화 및 셀러 커뮤니케이션 최적화
  👉 **[11번가 MD를 위한 AI 생산성 마스터클래스 웹 문서 보러가기](./11st_md_ai_masterclass.html)**

```mermaid
flowchart TD
    subgraph "기존 수동 프로세스 (Before)"
        A1[브랜드 SNS 방문] --> A2[수기 엑셀 트렌드 정리] --> A3[이메일/슬랙 수동 공유]
    end
    subgraph "AI 자동화 아키텍처 (After)"
        B1[Notion API] & B2[Slack API] --> C{Claude AI Engine}
        C -->|Vibe Coding| D[마진 계산기 자동화 대시보드]
        C -->|Data Summary| E[팀 슬랙 채널 자동 알림]
    end
    A3 -.->|MD 업무 리소스 50% 절감| C
    
    style C fill:#D97757,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#4A154B,stroke:#fff,stroke-width:2px,color:#fff
    style D fill:#4479A1,stroke:#fff,stroke-width:2px,color:#fff
