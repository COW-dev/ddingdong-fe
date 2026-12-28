# 의존성 업데이트 계획

> 기준: 2026-11-11 `pnpm outdated -r` 결과 패치/마이너 약 28개, 메이저 약 30개 밀려 있음

## 진행 원칙

- 위험도별로 단계를 나누고, 단계(또는 패키지)마다 PR을 따로 올린다.
- 각 단계마다 아래가 모두 통과해야 다음 단계로 넘어간다.

```bash
pnpm lint && pnpm check-types && pnpm test && pnpm build
```

---

## 단계별 계획

### 1단계: 패치·마이너 일괄 (PR 1개, 위험 낮음)

```bash
pnpm update -r
```

- ^ 범위 안에서만 올라감. **단, `pnpm update -r`은 `pnpm-workspace.yaml`의 catalog는 갱신하지 않음** → react, tailwindcss, @tailwindcss/postcss, react-query, zustand, @typescript-eslint/*, postcss, autoprefixer 등은 catalog 범위를 직접 수정한 뒤 `pnpm install`
- `packages/eslint-config`에 `typescript: catalog:` 필요. 없으면 typescript-eslint 8.73이 peer를 TS 6.0.3으로 채워 `@typescript-eslint` 플러그인이 2개로 갈라지고 `next lint`가 conflict로 실패함
- prettier 3.10 포맷 변경으로 `packages/shared/ui/Calendar/*` 2파일 lint 에러 → `eslint --fix`로 해결
- 대상: react/react-dom 19.3, @tanstack/react-query 5.107, zustand 5.1, tailwindcss 4.3, turbo 2.11, typescript-eslint 8.72, @radix-ui/react-switch 1.4, dayjs, chart.js, hls.js, prettier 등
- 확인: tailwind 4.3 적용 후 화면 육안 확인, 루트 `@tailwindcss/oxide-darwin-arm64` 버전 일치

### 2단계: 서로 엮이지 않은 메이저를 하나씩 (패키지별 작은 PR)

| 패키지 | 변경 | 비고 |
| --- | --- | --- |
| `@types/node` | 18 → 22 | ✅ #425. `engines: node>=22`에 맞춤. 26은 보류 |
| `@commitlint/*` | 20 → 21 | ✅ #425 |
| `lint-staged` | 16 → 17 | ✅ #425. 최소 Node 22.22.1 → 루트 `engines`도 상향 |
| `tailwind-merge` | 2 → 3 | tailwind v4 대응. `cn()` 결과 확인 |
| `react-cookie` | 7 → 8 | 쿠키 처리 확인 |
| `lottie-react` | 제거 | ✅ #425. 미사용 (`react-lottie-player`만 사용) |
| `@vercel/analytics` | 1 → 2 |  |
| `ky` | 1 → 2 | **별도 PR**. `_api/` fetcher·`ApiError` 영향, 테스트 필수 |
| `framer-motion` | 11 → 14 | `motion` 패키지로 이름 변경, import 경로 확인 |

### 3단계: 테스트·빌드 도구 묶음 (PR 1개)

- `vite` 8, `@vitejs/plugin-react` 6, `vite-tsconfig-paths` 6, `vitest`, `jsdom` 31, `@testing-library/jest-dom` 7, `vite-plugin-dts` 5, `vite-plugin-svgr` 5
- peer 의존성이 엮여 있어 함께 올려야 함
- `@dds/shared` 빌드와 vitest 모두 통과해야 함

### 4단계: Next 16 + ESLint (가장 큰 작업, PR 1개)

- `next`, `eslint-config-next`, `@next/third-parties` 15 → 16
- `eslint` 8 → 9 (flat config 전환, `packages/eslint-config`)
- `@sentry/nextjs` 8 → 최신 (Next 16 지원 버전 필요)
- `next lint` 제거 → `apps/web`의 `lint` / `lint:fix` 스크립트를 ESLint CLI로 교체, CI 확인
- `apps/web/middleware.ts` → `proxy.ts`, `export function middleware` → `export function proxy` (`config.matcher`는 그대로). codemod(`middleware-to-proxy`)가 처리하는지 확인
  - proxy는 Node.js 런타임 전용(edge 불가). 현재 파일은 헤더·쿠키·`NextResponse`만 써서 영향 없음
  - 서브도메인 분기(admin.* rewrite), 토큰 쿠키 리다이렉트, `/login`·`/admin` 접근 처리가 이 파일에 몰려 있음 → 전환 후 직접 확인
- 공식 codemod 먼저 실행

```bash
pnpm dlx @next/codemod@latest upgrade
```

### 5단계: 보류 / 별도 작업

- **`CreateTermModal` 간헐적 테스트 실패 수정**: 4단계(Next 16) 이후 진행. 의존성 업데이트와 무관하게 가끔 실패하므로, 그 전까지 이 테스트만 실패하면 재실행해서 확인
- **TypeScript 7**: 네이티브(Go) 버전. 생태계 호환성 확인 후 진행, 당분간 5.9 유지
- **Storybook 8 → 10, chromatic**: `@dds/shared` 스토리북에만 영향, 별도 작업
- **Renovate / Dependabot 도입**: 현재 설정 없음. 이번 업데이트 후 도입해 재누적 방지

---

## 고려해야 할 점 (방향을 정할 때)

1. **어디까지 올릴지**
   - 최신이 목표가 아님. TypeScript 7, Storybook 10, `@types/node` 26은 안 올리는 것도 선택지
   - 기준 예: 보안 패치 / EOL / 다른 패키지 업데이트에 필요한 것만 우선
2. **PR 분리 단위**
   - 한 번에 올리면 문제 원인을 찾을 수 없음
   - peer 의존성 묶음은 반드시 함께: vite 계열, Next + ESLint + Sentry, react + @types/react
   - PR 본문에 changelog 링크 첨부 (리뷰어가 lock diff만 보지 않도록)
3. **팀 일정**
   - Next 16 전환은 최소 하루 이상 소요. 기능 개발이 몰리는 시기 피하기
   - lock 파일 충돌 대비, 머지 타이밍 팀에 사전 공유
4. **런타임·배포 환경**
   - `engines: node>=22`인데 `@types/node`는 18. 배포 환경(Vercel 등)과 CI의 Node 버전 먼저 확인
   - 일부 메이저(vite 8, ESLint 등)는 최소 Node 버전을 올렸을 수 있음
5. **재누적 방지**
   - Renovate / Dependabot으로 패치·마이너를 주기적인 작은 PR로 받기

## 주의해야 할 점 (실수하면 깨지는 것)

1. **catalog 버전 관리**
   - 다수 버전이 `pnpm-workspace.yaml`의 `catalog:`로 관리됨. `apps/web/package.json`만 고치면 반영 안 됨
   - `@dds/shared`와 `apps/web`의 react / tailwind / vite 버전이 어긋나지 않게
2. **루트에 고정된 패키지**
   - `@tailwindcss/oxide-darwin-arm64`는 tailwind 버전과 반드시 일치
   - darwin-arm64 전용 바이너리이므로 CI(linux)에서 설치 동작 확인
3. **Next 16 + ESLint**
   - `next lint` 제거로 `pnpm lint`와 CI ESLint job이 바로 실패함
   - ESLint 9 flat config로 `packages/eslint-config` 재작성 필요
   - 전환 후 lint 결과 0건이면 설정 미적용일 수 있음. 일부러 에러를 넣어 잡히는지 확인
4. **ky 2**
   - `_api/`의 instance, `ApiError`, hooks(beforeRequest / afterResponse) 동작이 바뀌었을 수 있음
   - 토큰 재발급, 쿠키, 에러 메시지 상수 처리와 연결됨 → 로그인 / 로그아웃 / 401 처리 직접 확인
5. **Sentry**
   - 8 → 11로 메이저 3단계. 설정 파일 구조, instrumentation 방식 변경 가능성
   - 에러 수집이 조용히 끊겨도 빌드는 통과함 → 배포 후 테스트 에러로 대시보드 수신 확인
6. **화면 회귀**
   - tailwind 4.3, tailwind-merge 3, framer-motion 14는 타입 체크·테스트로 안 잡힘
   - 주요 페이지(메인, 동아리 상세, admin) 육안 확인
7. **테스트 환경**
   - jsdom / jest-dom / vitest 업데이트로 테스트가 깨지면, 테스트를 고치기 전에 환경 문제인지 실제 동작 문제인지 먼저 구분
8. **lock 파일**
   - `pnpm-lock.yaml`을 지우고 재생성하지 말 것 (보류한 패키지까지 전부 바뀜)
   - 단계마다 lock diff가 예상 범위인지 확인
9. **롤백**
   - 단계별 PR로 분리해 두면 문제 발생 시 해당 PR만 revert 가능 → 단계별로 따로 머지

---

## 참고

- ky 2, Sentry, ESLint 9, Next 16의 구체적인 breaking change는 공식 마이그레이션 가이드로 진행 전 반드시 재확인
- CI Node 버전과 배포 환경은 아직 확인하지 않음
