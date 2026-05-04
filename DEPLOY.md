# Kenkou AI Assessment — Deploy Guide
## From this folder to a live URL in ~15 minutes

---

## What you'll need
- A free GitHub account → https://github.com
- A free Vercel account → https://vercel.com (sign up with GitHub)
- Your Anthropic API key → https://console.anthropic.com

---

## Step 1 — Push the project to GitHub (5 min)

1. Go to https://github.com/new
2. Create a new repository:
   - Name: `kenkou-ai-assessment`
   - Visibility: **Private** (recommended)
   - Don't add a README or .gitignore (we already have them)
3. Click **Create repository**

4. Open your terminal and run:

```bash
cd kenkou-vercel          # navigate to this project folder

git init
git add .
git commit -m "Initial commit — Kenkou AI Assessment prototype"

# Replace YOUR_USERNAME with your GitHub username
git remote add origin https://github.com/YOUR_USERNAME/kenkou-ai-assessment.git
git branch -M main
git push -u origin main
```

---

## Step 2 — Deploy to Vercel (3 min)

1. Go to https://vercel.com → **Add New Project**
2. Click **Import Git Repository** → find `kenkou-ai-assessment` → click **Import**
3. On the configuration screen:
   - Framework Preset: **Other** (leave as default)
   - Root Directory: leave blank (`.`)
   - Build & Output Settings: leave all as defaults
4. Click **Deploy**

Vercel will build and deploy. In ~60 seconds you'll get a live URL like:
`https://kenkou-ai-assessment.vercel.app`

**But it won't work yet** — you need to add the API key first (Step 3).

---

## Step 3 — Add your Anthropic API key (2 min)

1. In Vercel dashboard → your project → **Settings** tab → **Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** paste your key (starts with `sk-ant-`)
   - **Environment:** tick all three (Production, Preview, Development)
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deployment → **Redeploy**

Your live URL is now fully working. Share it with your testers.

---

## Step 4 — Test it works

Open your Vercel URL.
You should see the Kenkou welcome screen with a **"Start My Assessment →"** button.
No API key prompt. Users just click and go.

If you see an error after starting the chat, double-check:
- The env variable name is exactly `ANTHROPIC_API_KEY` (case sensitive)
- You redeployed after adding the variable

---

## How to update the app later

Make any changes to the files, then:

```bash
git add .
git commit -m "Your change description"
git push
```

Vercel automatically redeploys on every push to `main`. No manual steps.

---

## How to update the product catalogue

Open `api/chat.js` → find the `CATALOGUE` constant at the top → edit the product details.
Commit and push — the updated catalogue goes live instantly.

---

## Local development (optional)

To run the app locally with hot reload:

```bash
npm install
cp .env.example .env.local
# Edit .env.local and paste your real API key

npm run dev
# App runs at http://localhost:3000
```

---

## Project structure

```
kenkou-vercel/
├── api/
│   └── chat.js          ← Serverless function (your API key lives here, server-side)
├── public/
│   └── index.html       ← The entire frontend (no API key in browser)
├── vercel.json          ← Routing config
├── package.json         ← Node config
├── .env.example         ← Template for environment variables (safe to commit)
├── .gitignore           ← Keeps secrets out of git
└── DEPLOY.md            ← This file
```

---

## User testing checklist

Send the live URL to 20–30 people (existing customers, Instagram followers).
After each session, ask:

1. Did the recommendation feel right for you?
2. Did the rationale make sense? Did you trust it?
3. Would you buy a product based on this?
4. Was anything confusing or off-putting?
5. How many questions before it felt like "too many"?

---

## Security notes

- Your `ANTHROPIC_API_KEY` is stored encrypted in Vercel. It is never sent to the browser.
- The `/api/chat` function validates and sanitises all inputs before calling Anthropic.
- Conversation history is capped at 40 turns, message content at 4,000 chars.
- No user data is stored anywhere — each session is stateless.

---

## Cost estimate (Vercel free tier)

- Vercel Hobby plan: **free** for up to 100GB bandwidth and unlimited serverless invocations
- Anthropic API cost: ~₹15–25 per complete assessment session (claude-sonnet-4)
- For 100 test users: ~₹1,500–2,500 in API costs total

---

## Support

Tech built by the Kenkou technology team.
Questions → technology@kenkou.in
