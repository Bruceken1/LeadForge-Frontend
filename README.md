# Lead Engine SaaS — v5
**Complete free-tier stack. No credit cards required.**

---

## All 8 API keys

| Secret | Get it at | Free limit | Card? |
|---|---|---|---|
| `JWT_SECRET` | Generate yourself | — | No |
| `GOOGLE_CLIENT_ID` | console.cloud.google.com (OAuth only) | Free | No |
| `GOOGLE_CLIENT_SECRET` | Same | Free | No |
| `SERPAPI_KEY` | serpapi.com | **100 searches/month** | No |
| `GEMINI_API_KEY` | aistudio.google.com | 1,500 req/day | No |
| `APOLLO_API_KEY` | app.apollo.io | Unlimited (fair use) | No |
| `HUNTER_API_KEY` | hunter.io | 50 searches/month | No |
| `RESEND_API_KEY` | resend.com | 3,000 emails/month | No |

**Zero credit cards required.**

---

## How to get each key

### JWT_SECRET
Run in terminal, copy the output:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### GOOGLE_CLIENT_ID + GOOGLE_CLIENT_SECRET
OAuth only — does NOT require billing on your Google Cloud project.
1. console.cloud.google.com → Create project
2. APIs & Services → Credentials → Create OAuth 2.0 Client ID
3. Application type: Web application
4. Authorised redirect URIs: `https://app.leadengine.dime-solutions.co.ke/auth/callback`

### SERPAPI_KEY
1. serpapi.com → Sign up free
2. Dashboard → API Key → copy it
100 free searches/month. No card required.
Each search returns up to 20 businesses. That's 2,000 leads/month free.

### GEMINI_API_KEY
1. aistudio.google.com → Get API Key
1,500 req/day free forever. No card required.

### APOLLO_API_KEY
1. app.apollo.io → Sign up → Settings → Integrations → API
Unlimited email credits (fair use). No card required.

### HUNTER_API_KEY
1. hunter.io → Sign up → Dashboard → API
50 domain searches/month free. No card required.

### RESEND_API_KEY
1. resend.com → Sign up → API Keys → Create
2. Domains → Add `dime-solutions.co.ke` → add the DNS records in Cloudflare
3,000 emails/month free. No card required.

---

## Deploy

```bash
cd worker
npm install
npm run db:create          # paste database_id into wrangler.toml
npm run db:migrate         # create all tables
npm run secrets            # 8 prompts, paste each key

# Edit wrangler.toml: set FRONTEND_URL and APP_DOMAIN to your actual domain
npm run deploy

# Frontend
cd ..
# Edit .env with your worker URL and Google Client ID
npm install && npm run build
# Upload dist/ to Cloudflare Pages → custom domain
```

---

## How SerpApi works in this codebase

SerpApi is synchronous — one HTTP call, results back immediately. No polling.

```
POST /api/scrape { keyword, location, max }
  → Worker calls: GET serpapi.com/search.json?engine=google_maps&q=restaurants+in+Nairobi
  → SerpApi returns: { local_results: [{ title, address, phone, website, rating, ... }] }
  → Worker upserts each result into leads table, deducts 1 credit per new lead
  → Background job completes in ~2 seconds
```

The 100/month free limit means 100 scrape runs × 20 leads = **2,000 new leads/month free**.
For incubation that is more than enough to validate the product with real users.

---

## Upgrade path for scraping

| Monthly leads needed | Solution | Cost |
|---|---|---|
| < 2,000 | SerpApi free | $0 |
| 2,000–10,000 | SerpApi Starter | $50/mo |
| 10,000+ | SerpApi Business or self-hosted open-source scraper | $130/mo or ~$5/mo VPS |
