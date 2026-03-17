# NovaTech Support Portal

Customer support portal for NovaTech — integrates with Salesforce MIAW (Messaging for In-App & Web).

## Local Preview
Just open `index.html` in your browser — no build step needed.

## Deploy to Vercel

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel
cd novatech-portal
vercel
# Follow prompts → copy the deployment URL
```

### Option B — Vercel Dashboard (no CLI)
1. Go to https://vercel.com → New Project
2. Import from GitHub (push this folder first) OR drag-drop the folder
3. Click Deploy → copy the URL (e.g. https://novatech-portal.vercel.app)

## Add Salesforce MIAW Snippet

After deploying, you get a URL like `https://novatech-portal.vercel.app`.

1. Go to Salesforce Setup → Embedded Service Deployments
2. Set Allowed Domains to your Vercel URL
3. Copy the generated JS snippet
4. Paste it inside `index.html` before `</body>` (see the marked section)
5. Redeploy: `vercel --prod`

## Files
- `index.html` — full portal page
- `vercel.json` — Vercel deployment config
