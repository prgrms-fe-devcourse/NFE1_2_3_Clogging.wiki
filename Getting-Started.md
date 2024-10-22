# 블로그 플랫폼 환경 세팅

## 기술 스택

### 프론트엔드
- **React.js with TypeScript**
- **Next.js** (서버 사이드 렌더링 및 라우팅)
- **TanStack Query** (서버 상태 관리)
- **Zustand** (클라이언트 상태 관리)
- **Tailwind CSS** (스타일링)

### 백엔드
- **Firebase** (Firestore, Authentication, Storage)

### 기타
- **ESLint**, **Prettier** (코드 품질 및 포맷팅)
- **TypeScript**

---

## 프로젝트 구조
```
blog-platform/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── post/
│   │   │   └── [id]/
│   │   │       └── page.tsx
│   │   ├── user/
│   │   │   └── [username]/
│   │   │       └── page.tsx
│   │   └── admin/
│   │       └── page.tsx
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── UserProfile.tsx
│   │   ├── PostList.tsx
│   │   ├── PostItem.tsx
│   │   ├── SearchBar.tsx
│   │   └── ThemeToggle.tsx
│   ├── hooks/
│   │   ├── usePosts.ts
│   │   └── useUser.ts
│   ├── store/
│   │   └── index.ts
│   ├── utils/
│   │   └── firebase.ts
│   └── types/
│       └── index.ts
│
├── public/
│   └── images/
│       └── logo.png
│
├── .env.local
├── .eslintrc.js
├── .prettierrc
├── next.config.js
├── package.json
├── tsconfig.json
└── tailwind.config.js
```
---

## 주요 컴포넌트 및 기능

### Header (src/components/Header.tsx)
- 로고, 검색바, 사용자 아이콘, 테마 토글 버튼 포함

### UserProfile (src/components/UserProfile.tsx)
- 사용자 프로필 이미지, 이름, 소개 표시

### PostGrid (src/components/PostGrid.tsx)
- 그리드 형태로 포스트 카드 목록 표시
- 무한 스크롤 구현

### PostCard (src/components/PostCard.tsx)
- 포스트 썸네일, 제목, 요약, 날짜 정보 표시

### SearchBar (src/components/SearchBar.tsx)
- 포스트 검색 기능

### ThemeToggle (src/components/ThemeToggle.tsx)
- 라이트/다크 모드 전환 기능

---

## 상태 관리

### TanStack Query
- 포스트 데이터 fetching 및 캐싱
- 무한 스크롤 구현

### Zustand
- 테마 상태 관리 (라이트/다크 모드)
- 검색 쿼리 상태 관리

---

## 스타일링
- Tailwind CSS를 사용하여 반응형 디자인 구현
- 다크 모드 지원

---

## 추가 고려사항

### 이미지 최적화
- Next.js의 Image 컴포넌트를 사용하여 이미지 최적화

### SEO 최적화
- Next.js의 Head 컴포넌트를 사용하여 메타 태그 관리

### 접근성
- ARIA 속성 추가로 접근성 개선

### 성능 최적화
- Code splitting
- Lazy loading

### 타입 안정성
- TypeScript의 정적 타입 검사를 활용하여 런타임 오류 감소
- 인터페이스와 타입 정의를 통한 코드 자동완성 및 문서화 개선

