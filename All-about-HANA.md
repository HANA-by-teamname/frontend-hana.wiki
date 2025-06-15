# 🏠 HANA 프론트엔드 Wiki

하나뿐인 유학생활을 위한 통합 플랫폼, HANA의 프론트엔드 개발 위키입니다.

- 👉 [Getting Started](./Getting-Started)
- 🔐 [Auth Flow](./Auth-Flow)
- 🛠 [Architecture](./Architecture)
- 📦 [API Contracts](./API-Contracts)
- 🎨 [UI Components](./UI-Components)
- 🤝 [Contributing Guide](./Contributing-Guide)
- 🚀 [Deployment](./Deployment)
- 🧭 [Project Overview & Features](./Project-Overview-&-Features)
- 🧰 [Tech Stack & Structure](./Tech-Stack-&-Structure)
- 👥 [Development Process & Collaboration](./Development-Process-&-Collaboration)
- 📈 [Future Plans & Improvements](./Future-Plans-&-Improvements)

> 본 Wiki는 팀원 간 이해 공유와 빠른 온보딩을 돕기 위한 문서입니다.

---

# 🚀 Getting Started

### 1️⃣ 프로젝트 클론

```bash
git clone https://github.com/HANA-by-teamname/frontend-hana.git
cd hana-second/hana-client
````

### 2️⃣ 의존성 설치

```bash
npm install
```

### 3️⃣ 개발 서버 실행

```bash
npm run dev
```

### 4️⃣ 접속

```
http://localhost:3000
```

### ✅ .env.local 예시

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_KAKAO_CLIENT_ID=...
NEXT_PUBLIC_GOOGLE_CLIENT_ID=...
```

> `.env.local`은 커밋 금지 (이미 .gitignore에 포함)

---

# 🔐 Auth Flow

### 로그인 흐름 요약

1. `/users/login` 요청 (이메일/소셜 로그인)
2. 실패 시 → 자동 회원가입
3. JWT 응답 시 → `localStorage` 저장
4. 이후 자동 로그인 처리 및 `/home` 이동

### 사용 기술

- Kakao OAuth (Redirect URI 방식)
- Google OAuth
- 자체 회원가입 (`/auth/signup-email`)

### 관련 파일

| 파일 위치                    | 설명                      |
|-----------------------------|---------------------------|
| `lib/api/auth.ts`           | 로그인, 회원가입 API      |
| `components/auth/SignupForm.tsx` | 회원가입 Form 컴포넌트 |
| `contexts/AuthContext.tsx`  | 로그인 상태 관리          |

> JWT는 브라우저 `localStorage`에 저장되며, `AuthProvider`를 통해 전역 상태로 관리됩니다.

---

# 🛠 프로젝트 구조

### 디렉토리 개요

| 폴더              | 설명                                                  |
|-------------------|--------------------------------------------------------|
| `app/`            | App Router 기반 페이지 라우팅 (`/home`, `/chatbot` 등) |
| `components/`     | 도메인별 UI 컴포넌트 (auth, chat, modals, profile 등)   |
| `components/ui/`  | 범용 UI 요소 (Button, Input 등)                         |
| `contexts/`       | React Context API (`AuthContext`, `ModalContext` 등)   |
| `hooks/`          | 커스텀 훅 (`useAuth`, `useModal`, `useScroll` 등)      |
| `lib/`            | API 요청 및 비즈니스 로직 (axios wrapper 등)           |
| `utils/`          | 날짜 포맷, 쿠키, 토큰 유틸 등                          |
| `public/`         | 정적 자산 (SVG, 이미지 등)                             |

### 스타일 가이드

- Tailwind CSS 기반 유틸 클래스 중심
- `components/ui/`는 shadcn/ui 커스텀 기반
- Pretendard 글꼴 사용

> 컴포넌트 이름은 `PascalCase`, 함수/변수는 `camelCase`

---

# 📦 API Contracts

### 기본 설정

- Axios 사용
- `lib/apiClient.ts`에서 기본 설정 (BASE_URL, 인터셉터 등)
: backend-HANA 레파지토리 참고

### 주요 API

#### 🔐 로그인

```

POST /users/login

````

```json
{
  "email": "test@example.com",
  "password": "1234"
}
````

응답:

```json
{
  "access_token": "JWT_TOKEN_HERE"
}
```

#### 🧑 회원가입

```
POST /users/signup
```

필드: 이메일, 비밀번호, 닉네임, 성별, 생일, 학교 등

> 자세한 스키마는 `lib/api/auth.ts` 참조

---

# 🎨 UI Components

### 구조

- `components/`는 기능 단위(`chat`, `auth`, `modals`)로 분리
- `components/ui/`는 범용 요소(Button, Input 등)

### shadcn/ui 구성

- Tailwind CSS + Radix 기반
- 별도 설치된 컴포넌트 없음 → 직접 구성

### 주요 컴포넌트 예시

| 파일                              | 설명                         |
|-----------------------------------|------------------------------|
| `ui/Button.tsx`                   | 공통 버튼                    |
| `chat/ChatInput.tsx`             | 챗 메시지 입력창             |
| `modals/StudentVerifyModal.tsx`  | 재학생 인증 모달             |
| `auth/SignupForm.tsx`            | 이메일 회원가입 폼          |
| `profile/ProfileImageUpload.tsx` | 프로필 이미지 업로더         |

> 공통 색상 및 그림자 등은 `tailwind.config.js`에서 커스텀 지정 가능

---

# 🤝 Contributing Guide

### 브랜치 전략

- 기능 단위 브랜치: `feat/`, `fix/`, `docs/` 등
- PR 병합 전 squash 권장

### 커밋 메시지 스타일

```bash
feat(auth): 카카오 로그인 연동 추가
fix(chat): 메시지 중복 전송 수정
docs: README 업데이트
````

### PR 규칙

* 명확한 제목 + 설명
* `Closes #이슈번호` 포함 시 자동 종료됨
* 불필요한 `console.log`, `TODO` 제거 후 PR

> 자세한 개발 흐름은 [[CONTRIBUTING.md](https://chatgpt.com/blob/main/CONTRIBUTING.md)](../blob/main/CONTRIBUTING.md) 참조


---

# 🚀 Deployment (Vercel)

### 배포 환경

- Vercel을 사용한 정적 배포
- `/hana-client` 내부 `next.config.js`, `public/`, `env` 기반

### 기본 설정

- `NEXT_PUBLIC_API_URL`: 백엔드 주소
- Vercel 환경변수 설정 필수

### 배포 트리거

- `main` 브랜치 merge → 자동 빌드
- 수동 배포 시 `.deploy-trigger` 파일 변경 후 커밋

### 참고

- 환경 변수는 Vercel UI에서 관리
- `vercel.json`은 현 단계에서 따로 사용하지 않음 : 디벨롭 예정

---

# 🧭 Project Overview & Features

하나뿐인 유학생활을 위한 통합 플랫폼, HANA는 다양한 국적의 외국인 유학생들이 한국 대학 생활에 보다 쉽게 적응할 수 있도록 학사/생활/네트워킹 정보를 통합 제공하는 서비스입니다.

### 🎯 프로젝트 목적

- 학사/행정 정보 통합 제공
- 언어 장벽 완화를 위한 다국어 UI 지원
- LLM 기반 챗봇으로 학사 Q&A 제공
- 관심 기능 저장, 검색 히스토리 등 사용자 중심 UX 설계

---

### 🛎️ 주요 기능 요약

| 영역 | 기능명 | 설명 |
|------|--------|------|
| 프론트엔드 | 홈 화면 구성 | 학사일정, 학식, 강의 등 카드형 UI |
| 프론트엔드 | 다국어 UI | 사용자 언어 설정에 따른 UI 전환 |
| 프론트엔드 | 검색 기능 | 인기 검색어, 최신순/인기순 정렬 지원 |
| 프론트엔드 | 챗봇 인터페이스 | LLM 기반 학사 챗봇 UX |
| 백엔드 | 로그인 / 회원가입 | JWT 발급, OAuth2(Kakao/Google) 지원 |
| 백엔드 | 피드 검색 / 관심목록 | 조건별 검색, 즐겨찾기 기능 |
| 백엔드 | 학사공지 수집 | TSV 기반 학사공지 크롤링 → DB 저장 |
| AI | 챗봇 응답 처리 | 학사/생활 관련 자연어 질의응답 처리 |

---

# 🧰 Tech Stack & Structure

### 🔧 기술 스택

| 영역 | 사용 기술 |
|------|-----------|
| 프론트엔드 | React, Next.js, Tailwind CSS, Shadcn/UI |
| 백엔드 | Node.js, Express, MongoDB, JWT, OAuth2 |
| AI | Langchain, Pinecone, HuggingFace, llama3 |
| 공통 | Vercel, GitHub, Notion, Discord, Papago API |

---

### 🗂️ 프로젝트 구조 (프론트 기준)

hana-client/
├── app/ # App Router 기반 페이지
├── components/ # 도메인별 UI 컴포넌트
├── components/ui/ # 범용 UI 요소
├── contexts/ # 글로벌 상태 관리
├── hooks/ # 커스텀 훅
├── lib/ # API 요청 및 로직
├── utils/ # 날짜/토큰 관련 유틸
├── public/ # 정적 자산

### 🎨 스타일 가이드

- 컴포넌트: PascalCase  
- 함수 및 변수: camelCase  
- 색상 및 그림자: tailwind.config.js에서 커스텀 정의

---

# 👥 Development Process & Collaboration

### 🧭 PM (김도현)

- 기획자에서 PM으로 전환하며 기술 흐름을 파악하고, 각 포지션과 소통 조율
- 기능 우선순위 및 일정 조정 주도

### 💻 프론트엔드 (이유정)

- API 명세와 라우트 불일치 문제 → 명세서 기준으로 통일
- 로그인 인증 → withAuth HOC 구성으로 페이지 접근 제한 처리
- Figma 변경사항 지속 반영 → UI 개발의 기준 일관성 확보

### 🛠 백엔드 (강동민)

- JWT 토큰에 user_id 포함 → 인증 미들웨어에서 사용자 검증 처리
- 보안성과 유지보수 관점에서 인증 로직 개선

### 🤖 AI (성의인)

- 초기 응답 지연 이슈 → chunk size와 overlap 튜닝 실험
- 챗봇 응답 품질과 속도 간 균형 확보

---

### 🧰 협업 도구

| 도구 | 사용 방식 |
|------|------------|
| GitHub | 브랜치 전략, 커밋 관리, PR 리뷰 |
| Notion | 회의록, 명세서, 일정 관리, 역할 분담 |
| Discord | 실시간 커뮤니케이션, 오늘의 스크럼 공유 |

---

# 📈 Future Plans & Improvements

| 항목 | 향후 계획 |
|------|-----------|
| 챗봇 | 사용자 언어 자동 감지 기반 응답 최적화, 응답 속도 개선 |
| 공지사항 | 다양한 학부 공지사항 크롤링 및 매칭 기능 확대 |
| 시간표 기능 | 사용자별 시간표 등록 및 조회 기능 구현 예정 |
| 검색 번역 UX | 실시간/사전 번역 방식 비교 후 UX 최적화 |
| 배포 | 환경 변수 자동화 및 배포 설정 고도화 (Vercel) |
| 사용자 테스트 | 다국적 대상 UT(User Test) 후 개선 적용 |
