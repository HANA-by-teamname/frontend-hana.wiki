### 🏠 1. Home

```md
# 🏠 HANA 프론트엔드 Wiki

하나뿐인 유학생활을 위한 통합 플랫폼, **HANA**의 프론트엔드 개발 위키입니다.

- 👉 [Getting Started](./Getting-Started)
- 🔐 [Auth Flow](./Auth-Flow)
- 🛠 [Architecture](./Architecture)
- 📦 [API Contracts](./API-Contracts)
- 🎨 [UI Components](./UI-Components)
- 🤝 [Contributing Guide](./Contributing-Guide)
- 🚀 [Deployment](./Deployment)

> 본 Wiki는 팀원 간 이해 공유와 빠른 온보딩을 돕기 위한 문서입니다.
```

---

### 📄 2. Getting Started

````md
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

````

---

### 🔐 3. Auth Flow

```md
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
````

---

### 🛠 4. Architecture

```md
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
```

---

### 📦 5. API Contracts

```md
# 📦 API Contracts

### 기본 설정

- Axios 사용
- `lib/apiClient.ts`에서 기본 설정 (BASE_URL, 인터셉터 등)

### 주요 API 예시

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

````

---

### 🎨 6. UI Components

```md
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
````

---

### 🤝 7. Contributing Guide

````md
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

````

---

### 🚀 8. Deployment

```md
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
````