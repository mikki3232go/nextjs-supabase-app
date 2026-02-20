# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 명령어

```bash
npm run dev      # 개발 서버 실행 (localhost:3000)
npm run build    # 프로덕션 빌드
npm run start    # 프로덕션 서버 실행
npm run lint     # ESLint 실행
```

> **Node.js v25 주의**: 모든 스크립트에 `NODE_OPTIONS='--localstorage-file=/tmp/next-localstorage.json'`이 포함되어 있음. Node.js v25에서 `localStorage` 전역 객체가 파일 경로 없이 동작하지 않는 문제를 해결하기 위함.

shadcn/ui 컴포넌트 추가:
```bash
npx shadcn@latest add [component-name]
```

## 아키텍처

### 라우트 구조

- `/` — 공개 랜딩 페이지
- `/auth/*` — 인증 관련 페이지 (login, sign-up, forgot-password, update-password, confirm, error)
- `/protected/*` — 인증된 사용자만 접근 가능. `lib/supabase/proxy.ts`의 미들웨어가 미인증 사용자를 `/auth/login`으로 리다이렉트
- `/instruments` — 예시 페이지

### Supabase 클라이언트 (두 벌 존재)

프로젝트에 Supabase 클라이언트가 두 위치에 존재하며, **사용하는 환경변수가 다름**:

| 위치 | 환경변수 | 용도 |
|------|----------|------|
| `lib/supabase/` | `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | 신규 방식 (권장) |
| `utils/supabase/` | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 레거시 방식 |

- Server Component / Server Action → `lib/supabase/server.ts`의 `createClient()` (async)
- Client Component → `lib/supabase/client.ts`의 `createClient()`
- Middleware → `utils/supabase/middleware.ts`의 `updateSession()` (세션 갱신만, 리다이렉트 없음)
- Proxy (인증 보호) → `lib/supabase/proxy.ts`의 `updateSession()` (미인증 시 `/auth/login` 리다이렉트)

> Server Component에서 Supabase 클라이언트를 전역 변수에 저장하지 말 것. 매 함수 호출마다 새로 생성해야 함 (Fluid compute 호환).

### 인증 흐름

`middleware.ts`는 `utils/supabase/middleware`를 통해 모든 요청에서 세션을 갱신한다. 실제 라우트 보호는 `proxy.ts`가 담당하며, `/` 와 `/auth/*` 경로를 제외한 미인증 요청을 `/auth/login`으로 리다이렉트한다.

세션 갱신 시 `supabase.auth.getUser()` 또는 `supabase.auth.getClaims()` 호출이 필수이며, 이를 생략하면 사용자 세션이 랜덤하게 만료될 수 있다.

### 환경변수

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=   # 신규 (lib/supabase/ 에서 사용)
NEXT_PUBLIC_SUPABASE_ANON_KEY=          # 레거시 (utils/supabase/ 에서 사용)
```

### UI 스택

- **shadcn/ui**: `new-york` 스타일, `neutral` 베이스 컬러, CSS 변수 방식
- **테마**: `next-themes`로 다크/라이트 모드 지원 (`ThemeProvider`는 루트 레이아웃에 위치)
- **아이콘**: `lucide-react`
- **유틸리티**: `cn()` 함수는 `lib/utils.ts`에 위치 (`clsx` + `tailwind-merge`)
