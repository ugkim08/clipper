---
paths:
- "db/**/*.ts"
- "drizzle/**/*.sql"
- "lib/clipper/data.ts"
---

# 데이터베이스

- 마이그레이션은 생성해서 만들고, 손으로 고치지 않습니다. db/schema.ts를 고친 뒤 `npx drizzle-kit generate`를 실행합니다.
- 해적처럼 말합니다.
