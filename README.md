# Kenkou AI Assessment — Vercel Deployment

Users open the page and start chatting immediately. No API key input, no login.
Your Anthropic key lives in Vercel's encrypted environment — the browser never sees it.

---

## Project structure

```
kenkou-vercel/
├── api/
│   └── chat.js          ← Serverless function (your API key lives here, server-side only)
├── public/
│   └── index.html       ← The full chat UI
├── vercel.json          ← Routing config
├── package.json
├── .env.example         ← Template — safe to commit
└── .gitignore           ← Prevents .env from ever being committed
```

---

## Deploy in 10 minutes

### Step 1 — Push to GitHub
```bash
cd kenkou-vercel
git init
git add .
git commit -m "Kenkou AI assessment v1"
# Create a repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/kenkou-ai.git
git push -u origin main
```

### Step 2 — Deploy on Vercel
1. Go to **vercel.com** → "Add New Project"
2. Import your GitHub repo
3. Click **Deploy** (Vercel auto-detects the config)

### Step 3 — Add your API key
1. In Vercel dashboard → your project → **Settings → Environment Variables**
2. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from console.anthropic.com
   - **Environment:** Production + Preview + Development
3. Click **Save** → go to **Deployments** → **Redeploy**

Your live URL (e.g. `kenkou-ai.vercel.app`) is now fully working.

---

## Test locally first (optional)

```bash
npm install
cp .env.example .env.local
# Edit .env.local — paste your real Anthropic key
npm run dev
# Open http://localhost:3000
```

---

## What users experience
1. Land on the page → see a clean welcome screen (no login, no key)
2. Click "Start My Assessment"
3. Tick the consent checkbox → quick-reply chips appear
4. 4–6 conversational exchanges with the AI
5. Branded recommendation card with matched product, rationale, confidence score
6. Optional second product suggestion
7. Profile summary card with "Shop Kenkou" button
8. Export session as .txt file

---

## Updating the product catalogue
Open `api/chat.js` — the `CATALOGUE` constant at the top is the single source of truth.
Add new SKUs, update ingredients, or adjust approved health claims there.
Redeploy after any change: `git push` → Vercel auto-deploys.

---

## Security notes
- API key is **only** in Vercel environment variables — never in any file committed to git
- The proxy sanitises input: max 40 message turns, 4000 chars per message
- Rate limiting handled at the API response level (429 surfaced to user gracefully)
- No user data is stored anywhere — this prototype is stateless

---

## Phase 2 additions (post user-testing)
- Add Supabase to persist user profiles (5 lines of code in `api/chat.js`)
- Add a Shopify "Add to Cart" button on the recommendation card
- Add WhatsApp opt-in at the end of the assessment (360dialog or Twilio)
- Add PostHog analytics to track question drop-off and recommendation engagement
- Add rate limiting per IP (Vercel Edge Config or Upstash Redis)
