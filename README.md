# Fintech PRD Generator

An AI-powered PRD generator built for fintech and payments product managers.
Powered by Claude (Anthropic). Deployable to Vercel in under 5 minutes.

---

## Deploy to Vercel (5 minutes)

### Step 1 — Get your Anthropic API key
1. Go to https://console.anthropic.com
2. Click **API Keys** → **Create Key**
3. Copy and save the key (you won't see it again)

### Step 2 — Deploy to Vercel
**Option A — via GitHub (recommended)**
1. Push this folder to a GitHub repo
2. Go to https://vercel.com → **Add New Project**
3. Import your GitHub repo
4. Click **Deploy** (no build settings needed)

**Option B — via Vercel CLI**
```bash
npm install -g vercel
cd prd-generator
vercel
```

### Step 3 — Add your API key as an environment variable
1. In your Vercel project dashboard, go to **Settings → Environment Variables**
2. Add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: `sk-ant-...` (your key from Step 1)
   - Environment: Production (and Preview if you want)
3. Click **Save**
4. Go to **Deployments** and **Redeploy** (so the env var takes effect)

### Step 4 — Done
Visit your Vercel URL (e.g. `your-project.vercel.app`) and test it.

---

## Project structure

```
prd-generator/
├── api/
│   └── generate.js       ← Vercel serverless function (secure API proxy)
├── public/
│   └── index.html        ← Frontend
├── vercel.json           ← Routing config
├── package.json
└── README.md
```

## How it works

1. User fills in the form and clicks Generate
2. Browser sends a POST to `/api/generate` (your Vercel function)
3. The serverless function reads `ANTHROPIC_API_KEY` from env and calls the Anthropic API
4. Response is returned to the browser
5. API key is never exposed to the client

## Customisation tips

- Edit the system prompt in `api/generate.js` to change the PRD style
- Add your name/branding to `public/index.html`
- Swap the font in the `<link>` tag for a different Google Font
- To embed in your portfolio, drop the `<iframe>` tag pointing to your Vercel URL

---

Built with Claude · https://anthropic.com
