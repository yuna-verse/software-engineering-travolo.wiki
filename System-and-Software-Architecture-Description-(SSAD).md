# System and Software Architecture Description (SSAD)

**Project**: Travolo – AI 기반 박물관·문화재 디지털 가이드 플랫폼  
**Version**: **v1.0 (모바일 앱 + 웹, React Native + Next.js 모노레포)**  
**Date**: 2025-11-09  
**Authors**: Travolo Team

---

## Version Control

| Date       | Author       | Changes                                                                 | Version |
| ---------- | ------------ | ----------------------------------------------------------------------- | ------- |
| 2025-11-09 | Travolo Team | 초기 SSAD 초안 (웹 중심) / 다이어그램 초안                                      | 0.1     |
| 2025-11-09 | Travolo Team | **RN 앱 + Next.js 모노레포 구조 반영, 오프라인/동기화/푸시 설계, 배포 파이프라인 통합** | **1.0** |

---

## 1. Introduction

### 1.1 Purpose of SSAD

이 문서는 Travolo v1.0의 **모바일 앱(React Native) + 웹(Next.js)** 모노레포 아키텍처를 설명합니다. 분석(컴포넌트·행위·엔터프라이즈 모델)과 설계(아키텍처 뷰, 객체/연산/클래스/구성 모델)를 포함하며, 오프라인/동기화/푸시 알림 및 단일 리포지토리 운영 지침을 명시합니다.

### 1.2 Standards and Conventions

- **Notation**: UML 2.x, C4 Model(Level 2/3), Mermaid Diagrams  
- **Process**: Risk-Driven + CI/CD, IaC 일부(Docker Compose)  
- **Naming**: PascalCase(Class), snake_case(DB), kebab-case(packages, routes), present-tense(Behaviors/Operations)  
- **Security**: OAuth2/JWT, OWASP ASVS 가이드, 모바일 안전 저장소(secure storage)

### 1.3 References

- Tech Stack: **React Native (Expo)**, **Next.js 15**, TypeScript, Tailwind CSS v4, TanStack Query, Framer Motion, Storybook, Vitest/Playwright, FastAPI, SQLModel, Pydantic, PostgreSQL, JWT, Email/Push Service, Docker Compose, Traefik, GitHub Actions, MSW  
- Monorepo 구조(요약): `apps/web (Next.js)`, `apps/mobile (React Native)`, `packages/ui`, `packages/api-sdk`, `packages/config`, `backend (FastAPI)`  
- 데이터 모델: POI / Artwork / Tour Course / Audio Guide / User (하단 ER 참조)

---

## 2. Architectural Analysis

### 2.1 Component Model

**핵심 컴포넌트** (도메인/기능 단위)

- **WEB-APP (Next.js 15)**: App Router, SSR/ISR, TanStack Query, i18n UI
- **MOBILE-APP (React Native)**: Expo, React Navigation, **오프라인 캐시/동기화**, 백그라운드 오디오 플레이, 푸시 알림
- **API-GW**: Traefik(리버스 프록시/로드밸런서), 라우팅/SSL/HTTP3
- **AUTH-SVC**: OAuth2/PKCE & JWT 발급/검증, 비밀번호 재설정/이메일 인증
- **USER-SVC**: 사용자/역할/권한
- **POI-SVC**: 박물관 POI 관리(위치/설명/이미지)
- **ARTWORK-SVC**: 작품 관리(메타/이미지)
- **AUDIO-SVC**: 음성 가이드(다국어), 스트리밍/다운로드, CDN 연동
- **COURSE-SVC**: 투어 코스 생성·편집·배정, 순서/언어/예상 소요시간
- **RECO-SVC**: 개인화 추천(코스/작품/동선), 규칙+ML Hybrid
- **SEARCH-SVC**: 텍스트/태그 검색(향후 벡터검색 확장)
- **NOTI-SVC**: 이메일/푸시 알림(비밀번호 복구, 재방문 리마인더, 근접 POI)
- **ASSET/CDN**: 이미지/오디오 정적 자산, 서빙 최적화
- **DB**: PostgreSQL (SQLModel), 인덱싱/파티셔닝
- **JOBS**: 비동기 잡(이메일/푸시 발송, 오디오 트랜스코딩, 사전 캐싱)
- **OBS**: 로깅/메트릭/트레이싱(OpenTelemetry), 대시보드

**Component Diagram (Logical)**

```mermaid
flowchart LR

  subgraph Client
    A1["Web App (Next.js)"]
    A2["Mobile App (React Native)"]
  end

  subgraph Edge
    T["Traefik API-Gateway"]
    CDN["CDN / Static Assets (Audio/Images)"]
  end

  subgraph Backend
    AUTH["Auth Service"]
    USER["User Service"]
    POI["POI Service"]
    ART["Artwork Service"]
    AUD["Audio Guide Service"]
    CRS["Tour Course Service"]
    RECO["Recommendation Service"]
    SRCH["Search Service"]
    NOTI["Notification Service"]
    JOBS["Async Jobs / Workers"]
  end

  DB[("PostgreSQL")]
  LOG["Observability (Logs/Tracing/Metrics)"]

  %% Client → API Gateway
  A1 -->|HTTPS| T
  A2 -->|HTTPS| T

  %% API Gateway → Backend Services
  T --> AUTH
  T --> USER
  T --> POI
  T --> ART
  T --> AUD
  T --> CRS
  T --> RECO
  T --> SRCH
  T --> NOTI

  %% Media Routing
  AUD --- CDN

  %% Backend Services → Database
  AUTH --> DB
  USER --> DB
  POI --> DB
  ART --> DB
  AUD --> DB
  CRS --> DB
  RECO --> DB
  SRCH --> DB
  NOTI --> DB
  JOBS --> DB

  %% Logging / Observability taps only (no direct coupling)
  AUTH -. logs .-> LOG
  CRS -. traces .-> LOG
  AUD -. metrics .-> LOG
```

**Component Specifications (발췌)**

- **COM-1 Mobile App (RN)**  
  *Attr*: device_id, offline_cache, push_token, locale  
  *Behaviors*: 오프라인 투어/오디오, 백그라운드 동기화, 근접 POI 알림, 재생 상태 저장  
  *Rel*: API-GW, NOTI, CDN

- **COM-2 Web App (Next)**  
  *Attr*: session, feature_flags  
  *Behaviors*: 로그인/탐색/코스선택/오디오재생(스트리밍), Admin 접근(선택)  
  *Rel*: API-GW, CDN

- **COM-3 Auth Svc**  
  *Attr*: token_ttl, issuer  
  *Behaviors*: PKCE/Password 로그인, 토큰발급/갱신, 비밀번호 재설정 메일  
  *Rel*: User Svc, NOTI, DB

- **COM-4 Audio Svc**  
  *Attr*: audio_url, lang, bitrate  
  *Behaviors*: 스트리밍/다운로드/메타 관리, HLS/Progressive  
  *Rel*: CDN, DB, Jobs(트랜스코딩)

> 나머지 서비스 명세는 Object Model 섹션 참고.

### 2.2 Behavior Model

**Capabilities → Behaviors**

- **CAP-01 Access & Auth**
  - **BH-01** 접속(웹/모바일)
  - **BH-02** 로그인/가입/로그아웃(정책 포함, PKCE on Mobile)
- **CAP-02 Explore & Plan**
  - **BH-03** POI/작품 탐색·검색
  - **BH-04** 개인화 코스 추천/선택
  - **BH-05** 투어 시작/진행 상태 동기화(모바일 오프라인 지원)
- **CAP-03 Audio Guide**
  - **BH-06** 오디오 가이드 재생(스트리밍/다운로드)
  - **BH-07** 다국어 전환/자막(향후)
- **CAP-04 Admin & Content**
  - **BH-08** 컨텐츠 등록(작품/오디오/코스)
  - **BH-09** 배포/버전 관리
- **CAP-05 Notify & Support**
  - **BH-10** 이메일/푸시 알림
  - **BH-11** 피드백/이슈 리포팅

**Behavior Overview (Use Case)**

```mermaid
flowchart TB
  U[Visitor/User] -->|BH-01| UI[Access UI]
  UI -->|BH-02| AUTH
  U -->|BH-03| SRCH
  U -->|BH-04| RECO
  U -->|BH-05| CRS
  U -->|BH-06| AUD
  Admin -->|BH-08| CMS[Admin UI]
  CMS -->|BH-09| ContentPipeline
  System -->|BH-10| NOTI
```

**Behavior Specs (예시)**

- **BH-02 로그인**: Trigger=Login submit, Pre=회원/비회원 페이지, Post=JWT 발급 & 세션/기기 바인딩, Exceptions=Invalid creds, rate-limit  
- **BH-06 오디오 재생**: Trigger=Play, Pre=권한/구매여부(향후), Post=HLS/Progressive 재생, Exceptions=네트워크/라이선스 실패

### 2.3 Enterprise Model

- **Generalization**: Content Services(POI/ART/AUD/CRS) ⊂ Domain Content Layer; Cross-Cutting Services(Auth/Noti/Reco/Search)  
- **Aggregation**: Course는 Artworks의 순서를 포함, Audio는 Artwork에 귀속

```mermaid
classDiagram
  class ContentService{+CRUD}
  class POIService
  class ArtworkService
  class AudioService
  class CourseService
  ContentService <|-- POIService
  ContentService <|-- ArtworkService
  ContentService <|-- AudioService
  ContentService <|-- CourseService
  CourseService o-- ArtworkService : contains
  ArtworkService o-- AudioService : has
```

---

## 3. System Design

### 3.1 Architectural Views

#### 3.1.1 System Topology (Layered / C4 Container)

```mermaid
C4Container
title Travolo – Container View
Person(visitor, "Visitor", "박물관 관람객")
System_Boundary(travolo, "Travolo Platform"){
  Container(web, "Web App", "Next.js 15", "브라우저 UI, SSR/ISR, TanStack Query")
  Container(mobile, "Mobile App", "React Native", "오프라인/동기화, 오디오 플레이")
  Container_Boundary(backend, "Backend Services"){
    Container(api, "API Gateway", "Traefik", "TLS, 라우팅, LB")
    Container(auth, "Auth Svc", "FastAPI", "OAuth2/JWT")
    Container(user, "User Svc", "FastAPI", "사용자/권한")
    Container(poi, "POI Svc", "FastAPI", "관심지 관리")
    Container(art, "Artwork Svc", "FastAPI", "작품 관리")
    Container(audio, "Audio Svc", "FastAPI", "스트리밍/다운로드")
    Container(course, "Course Svc", "FastAPI", "투어 코스")
    Container(reco, "Reco Svc", "FastAPI", "개인화 추천")
    Container(search, "Search Svc", "FastAPI", "검색")
    Container(noti, "Notification Svc", "FastAPI", "이메일/푸시")
    ContainerDb(db, "PostgreSQL", "RDB")
  }
  Container(cdn, "CDN", "Static/Media", "이미지/오디오")
}
Rel(visitor, web, "사용")
Rel(visitor, mobile, "사용")
Rel(web, api, "HTTPS")
Rel(mobile, api, "HTTPS + PKCE")
Rel(api, auth, "JWT 발급/검증")
Rel(api, user, "REST")
Rel(api, poi, "REST")
Rel(api, art, "REST")
Rel(api, audio, "REST/HLS")
Rel(api, course, "REST")
Rel(api, reco, "REST")
Rel(api, search, "REST")
Rel(api, noti, "REST")
Rel(audio, cdn, "미디어 제공")
Rel(auth, db, "SQLModel")
Rel(user, db, "SQLModel")
Rel(poi, db, "SQLModel")
Rel(art, db, "SQLModel")
Rel(audio, db, "SQLModel")
Rel(course, db, "SQLModel")
Rel(reco, db, "SQLModel")
Rel(search, db, "SQLModel")
Rel(noti, db, "SQLModel")
```

#### 3.1.2 System Deployment View

```mermaid
flowchart TB
  subgraph Client
    B1[Browser]
    B2[RN App]
  end
  subgraph Edge
    CF[Cloud Front / CDN]
    TR[Traefik LB]
  end
  subgraph Cluster
    N1[FastAPI Pods]
    N2[Jobs/Workers]
    DB[(PostgreSQL)]
    OBS[Logs/Metrics/Tracing]
  end

  B1 --> CF
  CF --> TR
  B2 --> TR
  TR --> N1
  N1 --> DB
  N2 --> DB
  N1 --> OBS
  N2 --> OBS
  N1 --- CF
```

#### 3.1.3 Protocols & Frameworks

- HTTP/1.1 + HTTP/2(+HTTP/3 at Traefik), REST/JSON  
- Auth: **OAuth2 PKCE (모바일)**, JWT(Access/Refresh), SameSite cookies(웹), Secure Storage(모바일)  
- Media: HLS/Progressive, Range Requests, CDN 캐시 정책  
- Observability: Structured Logging, Request ID, APM/Tracing(OpenTelemetry)

### 3.2 Object Model (서비스별 오브젝트/테이블)

**공통 Pydantic/SQLModel 엔티티**

- User(id, email, is_active, is_superuser, full_name, hashed_password, created_at, updated_at)  
- POI(id, name, location, description, image_url, created_at, updated_at)  
- Artwork(id, poi_id, title, artist, description, image_url, created_at, updated_at)  
- AudioGuide(id, artwork_id, title, description, audio_url, created_at, updated_at)  
- TourCourse(id, poi_id, name, description, language, estimated_duration, created_at, updated_at)  
- TourCoursesArtworksLinks(tour_course_id, artwork_id, created_at, updated_at)

**Object Interaction (예시)**

```mermaid
sequenceDiagram
  actor U as User
  participant UI as Web/Mobile UI
  participant CRS as Course Svc
  participant RECO as Reco Svc
  participant DB as PostgreSQL
  U->>UI: Select "Start Tour"
  UI->>RECO: getRecommendedCourse(user, poi)
  RECO->>DB: fetch history/preferences
  DB-->>RECO: data
  RECO-->>UI: recommended course
  UI->>CRS: getCourseDetails(courseId)
  CRS->>DB: SELECT * FROM courses, links, artworks
  DB-->>CRS: rows
  CRS-->>UI: course graph
```

### 3.3 Operations Model (Behavior → Operations)

- **OP-01 Login** (BH-02): Params=email/password(웹) or PKCE(모바일), Returns=JWT, Exceptions=401/429, Guards=rate-limit  
- **OP-02 Search Artworks/POI** (BH-03): Params=query/filters, Returns=list, Exceptions=400, Guards=pagination  
- **OP-03 Get Recommended Course** (BH-04): Params=userId/poi/lang, Returns=courseId, Exceptions=204(no content)  
- **OP-04 Start Tour & Sync** (BH-05): Params=courseId, Returns=state token, Sync(progress/location, **오프라인 큐**)  
- **OP-05 Stream/Download Audio** (BH-06): Params=artworkId/lang, Returns=HLS playlist or file, Exceptions=403/404/416  
- **OP-06 Admin Upload Audio** (BH-08): Params=metadata+file, Returns=assetUrl, Background=transcoding job

**OP-01 Login – Sequence**

```mermaid
sequenceDiagram
  participant UI as Web/Mobile UI
  participant AUTH as Auth Svc
  participant DB as PostgreSQL
  UI->>AUTH: POST /auth/login {email,pw or PKCE}
  AUTH->>DB: SELECT user, verify
  DB-->>AUTH: user row
  AUTH-->>UI: {access, refresh}
```

**OP-05 Audio Streaming – Sequence**

```mermaid
sequenceDiagram
  participant UI as Player
  participant API as API-GW
  participant AUD as Audio Svc
  participant CDN as CDN
  UI->>API: GET /audio/{artworkId}.m3u8
  API->>AUD: route
  AUD-->>CDN: ensure asset
  CDN-->>UI: m3u8 + segments
```

### 3.4 Class Model (Implementation Taxonomies)

- **Backend (FastAPI/SQLModel)**: `AuthService`, `UserService`, `POIService`, `ArtworkService`, `AudioService`, `CourseService`, `RecoService`, `SearchService`, `NotificationService`, Repositories(`UserRepo`, `ArtworkRepo`, ...), Schemas(Pydantic), Entities(SQLModel)  
- **Web (Next.js)**: App Router Pages, API SDK(`/packages/api-sdk`), UI Components(Storybook), State(TanStack Query hooks)  
- **Mobile (RN)**: Screens, Services(API SDK), Storage(**offline cache + sync queue**), Player Module

```mermaid
classDiagram
  class AuthService{+login()+refresh()+verify()}
  class UserRepo{+findByEmail()+save()}
  class UserEntity{email is_active hashed_password ...}
  AuthService --> UserRepo
  UserRepo --> UserEntity
```

### 3.5 Configuration Model

- **Monorepo**  
  ```
  travolo/
  ├─ apps/
  │  ├─ web/               # Next.js 15
  │  └─ mobile/            # React Native (Expo)
  ├─ packages/
  │  ├─ ui/                # 공유 UI 컴포넌트
  │  ├─ api-sdk/           # TS API 클라이언트
  │  └─ config/            # ESLint, tsconfig, env 스키마 등
  ├─ backend/              # FastAPI
  └─ scripts/              # 배포/유틸 스크립트
  ```
- **Docker Compose**: traefik, backend(api), db(postgres), worker(job), cdn(mock)  
- **CI/CD (GitHub Actions)**: monorepo 워크스페이스 캐시, **모바일/웹 병렬 빌드**, E2E(Playwright), 컨테이너 빌드/푸시, 배포, 스모크 테스트  
- **Secrets/Env**: `JWT_SECRET`, `DATABASE_URL`, `EMAIL_SMTP_*`, `CDN_BASE_URL`, `PUSH_*`

---

## 4. Common Definition Language (Glossary)

- **POI**: Point of Interest, 관람 동선의 기준 지점  
- **HLS**: HTTP Live Streaming, 오디오 스트리밍 방식  
- **Reco**: 개인화 추천, 규칙/모델 기반  
- **ISR**: Incremental Static Regeneration

---

## 5. Appendix

### A. ER Diagram (Authoritative)

```mermaid
erDiagram
    POI {
        uuid id PK
        varchar name
        varchar location
        varchar description
        varchar image_url
        datetime created_at
        datetime updated_at
    }

    USER {
        uuid id PK
        varchar email
        boolean is_active
        boolean is_superuser
        varchar full_name
        varchar hashed_password
        datetime created_at
        datetime updated_at
    }

    ARTWORKS {
        uuid id PK
        uuid poi_id FK
        varchar title
        varchar artist
        varchar description
        varchar image_url
        datetime created_at
        datetime updated_at
    }

    AUDIO_GUIDES {
        uuid id PK
        uuid artwork_id FK
        varchar title
        varchar description
        varchar audio_url
        datetime created_at
        datetime updated_at
    }

    TOUR_COURSES {
        uuid id PK
        uuid poi_id FK
        varchar name
        varchar description
        varchar language
        int estimated_duration
        datetime created_at
        datetime updated_at
    }

    TOUR_COURSES_ARTWORKS_LINKS {
        uuid tour_course_id PK,FK
        uuid artwork_id PK,FK
        datetime created_at
        datetime updated_at
    }

    POI ||--o{ ARTWORKS : contains
    POI ||--o{ TOUR_COURSES : has
    ARTWORKS ||--o{ AUDIO_GUIDES : has
    ARTWORKS }o--o{ TOUR_COURSES : linked_through
    TOUR_COURSES ||--o{ TOUR_COURSES_ARTWORKS_LINKS : contains
    ARTWORKS ||--o{ TOUR_COURSES_ARTWORKS_LINKS : belongs_to
```

### B. 모바일 v1.0 추가 설계 노트

- **오프라인 우선**: 메타데이터(코스/작품) + 선택 오디오 **사전 다운로드**, 백그라운드 동기화  
- **Conflict Handling**: 투어 진행상태 양방향 병합(last-write-wins + 이벤트 로그)  
- **푸시 알림**: 투어 시작/재개 리마인더, **근접 POI 진입**(기기 내 위치 권한)

### C. 성능/보안/운영 기준 (초안)

- P95 API < 200ms (메타 조회), Audio TTFB < 150ms(CDN 캐시 적중)  
- 보안 헤더/CSP/CSRF(웹), **Secure Storage & 코드사인(모바일)**  
- 에러 예산/SLO, 블루그린/점진 롤아웃, 피처 플래그

---

> 본 문서는 Travolo **v1.0**(모바일 + 웹, RN/Next.js 모노레포) 기준 구현 지침입니다.
