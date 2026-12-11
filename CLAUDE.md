# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소의 코드로 작업할 때 따를 안내입니다.

## 프로젝트

Clipper는 서울의 방문 반려견 미용 서비스 예약 앱입니다. 고객이 패키지, 동네, 시간을 고르면 서버가 예약 가능한 미용사를 배정합니다.

**vinext**(Vite 위에 구현한 Next.js App Router API)로 실행되고 **Cloudflare Workers**에 배포됩니다. 데이터베이스는 **Cloudflare D1**(SQLite)이며 **Drizzle ORM**으로 접근합니다. 코드는 Next.js 규칙(`app/` 라우트, `next/link`, `next/navigation`, `route.ts` 핸들러)에 맞춰 작성하지만, 빌드와 실행 환경은 Vite + `@cloudflare/vite-plugin`입니다(`vite.config.ts`와 `wrangler.jsonc` 참고). `next`는 설치되어 있지 않고, `next.config.ts`는 사실상 쓰이지 않습니다.

## 명령

처음 설정(로컬 D1은 `.wrangler/state/` 아래의 sqlite 파일이며 git에서 제외됩니다. Cloudflare 계정이나 환경 변수는 필요 없습니다):

```sh
npm install
npm run db:migrate:local   # wrangler d1 migrations apply DB --local (drizzle/를 읽음)
npm run db:seed:local      # scripts/seed.sql 실행 — 모든 행을 DELETE한 뒤 다시 시드함
npm run dev                # http://localhost:3000
```

그 밖의 스크립트:

- `npm run lint` — ESLint(flat config는 `eslint.config.mjs`에 있음)
- `npm run build` — Worker 결과물을 `dist/`에 빌드
- `npm run start` — 빌드된 Worker를 `wrangler dev --config dist/server/wrangler.json`으로 실행(먼저 `npm run build` 필요)
- `npm run preview` — build + start
- `npm run deploy` — Cloudflare에 배포(이것도 `dist/server/wrangler.json`을 읽음)
- `npm run cf-typegen` — `wrangler.jsonc`의 바인딩을 바꾼 뒤 `worker-configuration.d.ts`를 다시 만듦. 그 파일은 절대 손으로 고치지 않습니다.

타입 검사는 `npx tsc --noEmit`으로 합니다(이를 위한 스크립트는 없음). 포매터는 없습니다.

스키마 변경: `db/schema.ts`를 고친 뒤 `npx drizzle-kit generate`(설정은 `drizzle.config.ts`, 결과는 `drizzle/`)를 실행하고, 이어서 `npm run db:migrate:local`을 실행합니다. 생성용 npm 스크립트는 없습니다.

## 구조

- **DB 접근**: `lib/clipper/db.ts`의 `getDatabase()`가 `import { env } from "cloudflare:workers"`로 받은 `DB` 바인딩에서 Drizzle 클라이언트를 만듭니다. 이것은 Worker 실행 환경(서버 컴포넌트, 라우트 핸들러) 안에서만 작동합니다. 클라이언트 컴포넌트에서는 절대 import하지 않습니다. `app/api/booking-options/route.ts`는 `getDatabase()`를 쓰지 않고 같은 설정을 코드 안에 따로 두고 있습니다.
- **데이터 계층**: 쿼리는 `lib/clipper/data.ts`에 있습니다. 예약 쿼리는 미용사(left join — 미용사가 null일 수 있음)와 패키지를 join하고, 타임스탬프를 ISO 문자열로 바꿔 `AppointmentDetails` 형태(`lib/clipper/types.ts`)로 만듭니다. 그래서 서버와 클라이언트 사이를 넘길 수 있습니다.
- **미용사 배정**(`findAvailableGroomer`): 후보 = 그 동네를 맡는(`groomer_service_areas`) 활성 미용사 중, 해당 요일에 예약 가능한 `groomer_schedules` 행이 있고 그 행의 `start_time`/`end_time`("HH:MM" 문자열)이 요청 시간을 포함하는 미용사입니다. 그다음 취소되지 않은 예약이 겹치는 미용사를 뺍니다. 요일과 시각은 서울 시간이 아니라 **UTC**로 계산합니다.
- **예약 API**: `POST /api/bookings`는 필드를 검사하고, 패키지를 찾아 `endsAt`과 가격을 서버에서 계산합니다(클라이언트가 보낸 `endsAt`/`priceCents`/`durationMinutes`는 무시합니다). 미용사를 배정하고(없으면 409), 생성한 `CLP-XXXXXX` 예약 번호를 돌려줍니다. 예약 페이지는 `/appointments/[reference]`에 있습니다.
- **예약 UI**: `components/clipper/booking-flow.tsx`(클라이언트 컴포넌트, `/`에서 `home-variants.tsx`가 렌더링함)는 `/api/booking-options`를 불러와 코드에 고정된 `fallbackOptions`에 합칩니다. API는 패키지와 동네만 돌려줍니다. **시간대는 오직 그 파일에 고정된 대체 목록에서만 나옵니다.** 시간대 예약 가능 여부를 알려 주는 엔드포인트는 아직 없습니다.
- **페이지**: `app/appointments/*`는 `export const dynamic = "force-dynamic"`이 있는 서버 컴포넌트이며 D1을 직접 읽습니다.
- **UI 키트**: `components/ui/`는 shadcn/ui(new-york 스타일, Radix, `@tailwindcss/postcss`를 통한 Tailwind v4, `lib/utils.ts`의 `cn()`)이며 `components/ui/index.ts`에서 다시 내보냅니다. 페이지 스타일은 대부분 테마 토큰 대신 hex 색상을 직접 적은 인라인 Tailwind를 씁니다.
- **금액**: 정수 `*_cents` 열에 저장하지만 값은 원 단위 KRW입니다(예: `95000` = ₩95,000). `` `₩${cents.toLocaleString("ko-KR")}` ``로 표시합니다.
- 경로 별칭 `@/*`는 저장소 루트를 가리킵니다.
- **규칙**: 테스트 러너가 없습니다. 새로 만들지 말고 `npx tsc --noEmit`을 씁니다.

## 응답·문서 작성 규칙
- 사용자에게 보이는 모든 글(진행 메모, 최종 답변, 질문, 요약, 버튼 문구)은 한국어 합쇼체로 씁니다.
- 작업이 길어지거나 서브에이전트·도구 결과가 영어여도 사용자에게 보이는 글은 한국어로 씁니다.
- 일상에서 쓰지 않는 한자어·전문 용어(예: 환류, 멱등)는 쉬운 말로 풀어 씁니다.
- 코드·명령·경로·오류 원문은 그대로 둡니다.
- 보고 형식은 출력 스타일 STE Korean(`~/.claude/output-styles/ste-korean.md`)을 따릅니다.
- 새로 만드는 문서(Markdown 등)는 한국어 합쇼체로 씁니다. 코드·식별자·명령은 원문 그대로 둡니다.
- 이미 있는 문서를 고칠 때는 그 문서의 언어를 따릅니다.
