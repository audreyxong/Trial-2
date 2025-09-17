# IMI Service Report — Vercel Ready (Next.js SSR)

This repo is ready to import to Vercel.

## Local
```bash
npm i
npm run dev
```

## Deploy on Vercel
1. Push to a Git provider (GitHub/GitLab/Bitbucket) or use Vercel's "Import Project" and select this folder.
2. Framework preset: **Next.js**
3. Build command: **next build** (default)
4. Output directory: **.vercel/output** (handled automatically)
5. Environment variables: none required.

## Notes
- Print-friendly CSS with page numbers is included (`@media print`).
- No serverless API is required for this version.
