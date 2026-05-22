# git·pulse 💓
 
> Instantly visualize any public GitHub repository's health — commit velocity, issue pressure, contributor diversity, and a composite score.
 
**[Live demo →](https://your-url.azurestaticapps.net)**
 
---
 
## Architecture
 
```
┌─────────────────────────┐        ┌──────────────────────────────┐
│   Frontend (Vite/JS)    │  HTTP  │  Backend (Spring Boot / Java) │
│   GitHub Pages /        │ ─────► │  Azure App Service            │
│   Azure Static Web Apps │        │  GET /api/repo/{owner}/{repo} │
└─────────────────────────┘        └──────────────┬───────────────┘
                                                   │ GitHub REST API v3
                                                   ▼
                                          github.com/api
```
 
The Spring Boot backend:
- Fans out 4 concurrent GitHub API calls per request (repo info, contributors, commit activity, merged PRs)
- Computes the health score server-side
- Caches results for 5 minutes (Caffeine)
- Returns a single clean JSON response
The Vite frontend is a thin rendering layer — no business logic.
 
---
 
## Health score (0–100)
 
Each signal contributes up to 20 points:
 
| Signal | What it measures |
|--------|-----------------|
| **Recency** | Days since last push |
| **Issue ratio** | Open issues ÷ stars |
| **PR throughput** | Total merged PRs |
| **Contributors** | Contributor diversity |
| **Commit rhythm** | Active weeks out of last 26 |
 
---
 
## Tech stack
 
| Layer | Choice |
|-------|--------|
| Backend language | Java 21 |
| Backend framework | Spring Boot 3.2 |
| Caching | Caffeine (in-memory, 5 min TTL) |
| Frontend build | Vite 5 |
| Frontend language | Vanilla JS (ES modules) |
| Backend hosting | Azure App Service |
| Frontend hosting | GitHub Pages |
| CI/CD | GitHub Actions |
| API | GitHub REST API v3 |
 
---
 
## Running locally
 
### Backend
 
```bash
cd backend
./mvnw spring-boot:run
# API available at http://localhost:8080
# Try: curl http://localhost:8080/api/repo/facebook/react
```
 
Optional — set a GitHub token to raise rate limits from 60 to 5,000 req/hr:
 
```bash
GITHUB_TOKEN=ghp_your_token ./mvnw spring-boot:run
```
 
### Frontend
 
```bash
cd frontend
npm install
npm run dev
# Proxies /api → http://localhost:8080 automatically
```
 
Open http://localhost:5173
 
---
 
## Deploying
 
### Backend → Azure App Service
 
1. Create an App Service (Java 21, Linux) in the [Azure Portal](https://portal.azure.com)
2. Download the **Publish Profile** from the App Service overview
3. Add it as a repo secret: `AZURE_PUBLISH_PROFILE`
4. Add your App Service name as: `AZURE_APP_NAME`
5. Optionally add `GITHUB_TOKEN` as an App Service environment variable
6. Push to `main` — CI/CD in `backend/.github/workflows/deploy.yml` handles the rest
### Frontend → GitHub Pages
 
1. Repo Settings → Pages → Source: **GitHub Actions**
2. Add secret `VITE_API_BASE` = your App Service URL (e.g. `https://git-pulse-api.azurewebsites.net`)
3. Push to `main` — `frontend/.github/workflows/pages-deploy.yml` handles it
---
 
## Project structure
 
```
git-pulse/
├── backend/                          # Spring Boot API
│   ├── src/main/java/dev/gitpulse/
│   │   ├── GitPulseApplication.java  # Entry point
│   │   ├── controller/
│   │   │   └── RepoController.java   # GET /api/repo/{owner}/{repo}
│   │   ├── service/
│   │   │   ├── GitHubClient.java     # GitHub API calls
│   │   │   ├── RepoService.java      # Orchestration + caching
│   │   │   └── ScoreService.java     # Health score logic
│   │   ├── model/
│   │   │   └── RepoReport.java       # Response record
│   │   └── config/
│   │       └── AppConfig.java        # CORS + RestTemplate
│   ├── src/test/...                  # JUnit 5 unit tests
│   ├── pom.xml
│   └── .github/workflows/deploy.yml
│
└── frontend/                         # Vite frontend
    ├── src/
    │   ├── main.js                   # App entry + rendering
    │   └── style.css
    ├── index.html
    ├── vite.config.js                # Dev proxy → localhost:8080
    └── .github/workflows/pages-deploy.yml
```
 
---
 
## API reference
 
```
GET /api/repo/{owner}/{repo}
```
 
Example response (abbreviated):
 
```json
{
  "fullName": "facebook/react",
  "healthScore": 82,
  "scoreBreakdown": {
    "recency": 20,
    "issueRatio": 16,
    "prThroughput": 20,
    "contributors": 20,
    "commitRhythm": 6
  },
  "verdict": "This repo is thriving...",
  "contributors": [...],
  "weeklyCommits": [12, 8, 0, 24, ...]
}
```
 
```
GET /actuator/health   → {"status":"UP"}
```
