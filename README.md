## What it does
 
Paste any public GitHub URL and get a scored health report in seconds:
 
- **Health score (0–100)** — composite of five weighted signals
- **Commit activity** — 52-week sparkline showing rhythm over time
- **Issue pressure** — open issues relative to repo size
- **PR throughput** — merged PR count as a community engagement signal
- **Contributor breakdown** — top 8 contributors with relative commit bars
- **Recency** — color-coded freshness of last push
No login. No API key required for public repos (GitHub's unauthenticated limit: 60 req/hr).
 
---
 
## Tech stack
 
| Layer | Choice |
|-------|--------|
| Frontend | Vanilla JS (ES modules) |
| Build | Vite 5 |
| Hosting | Azure Static Web Apps |
| CI/CD | GitHub Actions |
| API | GitHub REST API v3 (unauthenticated) |
 
---
 
## Score methodology
 
Each signal contributes up to 20 points:
 
| Signal | What it measures |
|--------|-----------------|
| **Recency** | Days since last commit |
| **Issue ratio** | Open issues ÷ stars (engagement proxy) |
| **PR throughput** | Total merged PRs |
| **Contributors** | Contributor count diversity |
| **Commit rhythm** | Active weeks out of last 26 |
 
---
 
## Running locally
 
```bash
git clone https://github.com/your-username/git-pulse.git
cd git-pulse
npm install
npm run dev
```
 
Open http://localhost:5173
 
### Optional: raise the rate limit
 
Create `.env.local` with a GitHub personal access token (no scopes needed for public repos):
 
```
VITE_GITHUB_TOKEN=ghp_your_token_here
```
 
This raises the limit from 60 to 5,000 requests/hour.
 
---
 
## Deploying
 
### Azure Static Web Apps (recommended)
 
1. Create a Static Web App in the [Azure Portal](https://portal.azure.com)
2. Connect your GitHub repo — Azure will create the workflow automatically
3. Copy the deployment token to `Settings → Secrets → AZURE_STATIC_WEB_APPS_API_TOKEN`
4. Push to `main` — CI/CD handles the rest
### GitHub Pages
 
1. Go to repo **Settings → Pages → Source → GitHub Actions**
2. Update `vite.config.js`: set `base: '/git-pulse/'`
3. Push to `main`
---
 
## Project structure
 
```
git-pulse/
├── index.html
├── src/
│   ├── main.js       # App entry — DOM wiring & rendering
│   ├── api.js        # GitHub API client
│   ├── score.js      # Health score computation
│   └── style.css     # All styles (CSS variables + animations)
├── .github/
│   └── workflows/
│       ├── azure-deploy.yml
│       └── pages-deploy.yml
├── staticwebapp.config.json
└── vite.config.js
```
 
