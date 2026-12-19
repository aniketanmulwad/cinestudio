# CineStudio AI

Frontend demo for an AI video and image studio. Generation is simulated until a real model API is connected.

## Run locally
1. Install Node.js 20 or newer.
2. Run `npm install`
3. Run `npm run dev` and open http://localhost:3000

## Deploy
Push this folder to GitHub, then import it at vercel.com. Vercel detects Next.js automatically.

## Adding real models later
- Put API keys in `.env.local` (local) or Vercel Environment Variables (deploy). Never in client code.
- Add a server route at `app/api/generate/route.ts` that calls OpenRouter or DashScope (Alibaba Wan).
- Replace `notConnected` in `lib/ai/providers.ts` with a provider that calls that route.
