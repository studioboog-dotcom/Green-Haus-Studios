# Green Haus Studios — Next.js + Tailwind

## Local dev
1. Install dependencies
   ```bash
   npm install
   ```
2. Start dev server
   ```bash
   npm run dev
   ```
3. Open http://localhost:3000

## Configure
- Put your images in `public/images/`.
- Replace Formspree URL in `app/contact/page.js` with your form endpoint or set `NEXT_PUBLIC_FORMSPREE_URL`.

## Deploy to Vercel
1. Create a new repo and push code.
2. Log into Vercel, import the repo (Vercel will auto-detect Next.js).
3. Set Environment Variables (if using): `NEXT_PUBLIC_FORMSPREE_URL`.
4. Deploy — Vercel will build and give you a live URL.