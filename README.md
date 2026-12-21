<div align="center">

![PRISM Banner](./docs/assets/banner.svg)

# PRISM

**국가 교육과정 기반 생성형 AI 인터랙티브 스토리텔링 교과서 플랫폼**  
*Next-Generation AI-Powered Interactive Storytelling Textbook Platform*

![React](https://img.shields.io/badge/React-19_TypeScript-3178C6?style=flat-square&logo=react&logoColor=61DAFB) ![AI](https://img.shields.io/badge/AI-Google_Gemini-7C3AED?style=flat-square&logo=google&logoColor=white) ![Backend](https://img.shields.io/badge/Backend-Firebase_Firestore-DD2C00?style=flat-square&logo=firebase&logoColor=white) [![CI](https://github.com/ll7098ll/prism/actions/workflows/ci.yml/badge.svg)](https://github.com/ll7098ll/prism/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-6366F1?style=flat-square)](./LICENSE)

[✨ 핵심 기능](#-핵심-기능) · [🔄 아키텍처](#-아키텍처-및-워크플로) · [🚀 빠른 시작](#-6-설치-및-환경-세팅-quick-start)

</div>

---

## ✨ 핵심 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f1.svg" width="32" align="left" hspace="10" alt="국가별 교육과정 &amp; 교과 모듈 체계" />
      <strong>국가별 교육과정 & 교과 모듈 체계</strong><br/><br/>
      한국·미국·일본 등 다국어 교육과정 프로필을 설정하고 과목별 학습 모듈을 맞춤형으로 탐색합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f2.svg" width="32" align="left" hspace="10" alt="생성형 AI 인터랙티브 스토리 모드" />
      <strong>생성형 AI 인터랙티브 스토리 모드</strong><br/><br/>
      Google Gemini API와 결합해 추상적 교과 개념을 참여형 스토리텔링과 탐구 대화로 경험합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f3.svg" width="32" align="left" hspace="10" alt="어휘 · 대시보드 · 형성평가 통합 루프" />
      <strong>어휘 · 대시보드 · 형성평가 통합 루프</strong><br/><br/>
      핵심 어휘 학습, 스토리 체험, 형성평가 퀴즈, 성취 배지(Achievements)까지 완결된 학습 사이클을 제공합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f4.svg" width="32" align="left" hspace="10" alt="Firebase 인증·Firestore 보안 규칙 완비" />
      <strong>Firebase 인증·Firestore 보안 규칙 완비</strong><br/><br/>
      학습자 프로필과 진도 데이터를 Firestore 보안 명세(<code>firestore.rules</code>, <code>security_spec.md</code>)에 따라 안전하게 관리합니다.
    </td>
  </tr>
</table>

---

## 🔄 아키텍처 및 워크플로

<div align="center">

![PRISM Architecture & Workflow](./docs/assets/architecture.svg)

</div>

---

## 🎯 1. 서비스 선순환 구조 (Value Flow)

학습자의 정보가 콘텐츠에 즉각적으로 반영되어, 선순환적인 학습 동기를 부여합니다.

```mermaid
graph LR
    classDef user fill:#FF9A9E,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ai fill:#a18cd1,stroke:#fff,stroke-width:2px,color:#fff;
    classDef content fill:#fbc2eb,stroke:#fff,stroke-width:2px,color:#fff;
    
    A["👤 사용자 학교급/관심사 주입"]:::user --> B{"🤖 AI 스토리 엔진"}:::ai
    B --> C["📚 개인화된 학습 콘텐츠"]:::content
    C --> D["⚡ 높은 학습 몰입도"]:::content
    D --> E["🏆 학습 결과 및 업적 달성"]:::content
    E --> F["🔥 다음 학습 동기 부여"]:::content
    F --> A
```

---

## 📖 2. 핵심 가치 (Core Values)

| 🎯 Core Value | 💡 Description | 🛠 Technology / Feature |
| :--- | :--- | :--- |
| **몰입형 경험** | 비주얼 노벨 스타일의 인터페이스 및 Particles 인공지능 효과 | `React`, `Framer Motion`, `Magic UI` |
| **초개인화 학습** | 관심사와 학교급(초/중/고)을 AI가 인지하여 맞춤형 시나리오 & 어조 생성 | `Gemini 3 Flash Prompting` |
| **글로벌 스케일** | 8개국 × 3개 학교급 × 3개 과목 × 4개 단원 = 총 288개 표준형 모듈 탑재 | `i18n`, `Global Curriculum Schema` |
| **데이터 영속성** | Firebase 기반 학습 이력 보존 및 기존 프로필/성취도 자동 연동 | `Firebase Firestore / Auth` |

---

## 🚀 3. 학습 · 제작 세부 기능

- 🧠 **에이전틱 스토리 엔진**: **Gemini 3 Flash (`gemini-3-flash-preview`)** 모델을 활용, 학습자의 **학교급(초등/중등/고등)** 에 최적화된 문장 길이 및 어휘 수준으로 시나리오를 동적 생성합니다.
- 🎨 **멀티모달 시각화**: **Gemini 2.5 Flash Image** 를 이용하여 장면별 맞춤형 테마 및 배경 이미지를 실시간 렌더링합니다.
- 🌍 **글로벌 교육과정**: 한국, 미국, 일본, 영국 등 8개국 표준 교육과정 기반 **288개 모듈** 이 내장되어 있습니다.
- 🎮 **인터랙티브 활동**: 학년별 수준에 맞춘 용어 매칭 게임, 가치 판단 투표, 사례 연구 퀴즈를 제공합니다.
- ✨ **프리미엄 UI/UX**: 2단 뷰와 피처 하이라이트를 결합한 **몰입형 랜딩 / 로그인 인터페이스** 가 적용되어 있습니다.

---

## 🛠 4. 기술 스택 (Tech Stack)

### 💻 Frontend
> 사용자 경험 중심의 반응형/애니메이션 웹 아키텍처
* **Core**: `React 18` (Vite), `TypeScript (Strict)`
* **Styling**: `Tailwind CSS`, `Magic UI`, `Lucide React`

### ⚙️ Backend & AI
> 서버리스 인증 및 멀티모달 대형 언어 모델 통신
* **Database & Auth**: `Firebase` (Firestore, Authentication)
* **Intelligence**: `Google Gemini API` (`gemini-3-flash-preview`, `gemini-2.5-flash-image`)

---

## 📂 5. 프로젝트 문서 (Documentation)

PRISM의 전체 시스템 및 비즈니스 로직을 체계적으로 파악하기 위한 문서들입니다.

| Category | Document Link | Description |
| :--- | :--- | :--- |
| **Planning** | [01. 프로젝트 기획서](./docs/01_PROJECT_PROPOSAL.md) | 최초 기획 의도, 핵심 컨셉, 마일스톤 및 로드맵 |
| **Analysis** | [02. 요구사항 분석서](./docs/02_REQUIREMENT_ANALYSIS.md) | 기능적/비기능적 요구사항 및 제약사항 정의 |
| **Design** | [03. 시스템 아키텍처](./docs/03_SYSTEM_ARCHITECTURE.md) | 시스템 구성도, 데이터 흐름도, ADR(의사결정) 기록 |
| **UI/UX** | [04. 디자인 규격](./docs/04_DESIGN_SYSTEM_SPEC.md) | 타이포그래피, 컴포넌트, 테마 엔진 시각 규격 |
| **Data** | [05. 데이터베이스 설계](./docs/05_DATABASE_SCHEMA_ERD.md) | NoSQL 스키마, 컬렉션 구조 및 ERD |
| **Dev** | [06. 구현 상세](./docs/06_IMPLEMENTATION_DETAIL.md) | 핵심 실무 로직 스니펫, 에이전트 연동 일지 |
| **Test** | [07. 검증 및 품질](./docs/07_TEST_VERIFICATION.md) | 테스트 케이스, 통합 테스트 전략 및 트러블슈팅 |
| **Summary** | [08. 성과 보고서](./docs/08_FINAL_PROJECT_REPORT.md) | 프로젝트 총평, 달성 목표 추적 및 향후 계획 |
| **Guide** | [API 레퍼런스](./docs/API_REFERENCE.md) <br/> [사용자 매뉴얼](./docs/USER_MANUAL.md) | 코드 레벨 분석 및 실사용자 관점의 가이드 문서 |
| **Dev Log** | [개발 일지 색인](./docs/DEVELOPMENT_LOG.md) | 스프린트별 상세 개발 일지 및 마일스톤 아카이브 |

---

## 💻 6. 설치 및 환경 세팅 (Quick Start)

### 🔑 6.1 환경 변수 설정
`.env` (또는 `.env.local`) 파일을 루트에 생성하고 본인의 API Key를 입력합니다:
```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_GEMINI_API_KEY=your_gemini_api_key
```

### 🏃‍♂️ 6.2 패키지 설치 및 실행
```bash
# 종속성 설치
npm install

# 개발 서버 실행 (기본 3000포트)
npm run dev
```

---

<div align="center">
  <p>© 2026 PRISM — Personalized Reactive Interactive Story Module. All Rights Reserved.</p>
</div>
