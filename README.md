# PromptPolish (v0.1)

A tiny single-page prompt polisher for coding tasks.

## Local preview

```bash
cd /root/.openclaw/workspace/projects/promptpolish
python3 -m http.server 5173
# open http://127.0.0.1:5173
```

## Deploy to Vercel (recommended)

### 1) Create a Vercel project
From this directory:

```bash
vercel
```

Choose:
- Framework: **Other**
- Output: static

### 2) Attach custom domain
In Vercel Dashboard → Project → Settings → Domains
- add: `prompt.lingyicai.xyz`

### 3) DNS
Create a DNS record for the subdomain (wherever lingyicai.xyz is managed):
- Type: `CNAME`
- Name: `prompt`
- Value: the Vercel domain shown in the dashboard (e.g. `cname.vercel-dns.com` or your assigned target)

## Update GitHub CTA

Edit `index.html`:

```js
const GITHUB_REPO_URL = "https://github.com/<you>/<repo>";
```

