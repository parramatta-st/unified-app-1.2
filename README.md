# Success Tutoring — Unified Portal (Feedback + Print)

One Next.js app (mobile-first) with Feedback + Print, password login, CSV sources, logging to Apps Script.
This v1.2 includes `@types/papaparse` and `@types/cookie` for type-safe Vercel builds.

## Local
```bash
cp .env.local.example .env.local
npm install
PORT=3000 npm run dev
```

## Vercel
```bash
npx vercel link
# add env vars in project settings or via CLI
npx vercel --prod
```
