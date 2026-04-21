# System Architecture

## 🏗️ Architecture Overview

ConversionRateCHAOSS follows a **client-server architecture** with an asynchronous data pipeline:

```
┌─────────────────────────────────────────────────────────┐
│                     USER BROWSER                        │
│                                                         │
│   ┌─────────────────────────────────────────────────┐  │
│   │           React Frontend (Vercel)               │  │
│   │  ┌──────────┐ ┌──────────┐ ┌────────────────┐  │  │
│   │  │ Dashboard│ │ Compare  │ │ Token Switcher │  │  │
│   │  │  View    │ │  View    │ │    Banner      │  │  │
│   │  └──────────┘ └──────────┘ └────────────────┘  │  │
│   │         axios HTTP requests (JSON)              │  │
│   └───────────────────┬─────────────────────────────┘  │
└───────────────────────│─────────────────────────────────┘
                        │ HTTPS
┌───────────────────────▼─────────────────────────────────┐
│              FastAPI Backend (Render)                    │
│                                                         │
│   ┌──────────────────────────────────────────────────┐  │
│   │                 server.py                        │  │
│   │   /analyze   /repos/:owner   /keys   /cache      │  │
│   └────────────────────┬─────────────────────────────┘  │
│                        │                                │
│   ┌────────────────────▼─────────────────────────────┐  │
│   │              In-Memory TTL Cache                 │  │
│   │         (analyze: 1hr, repos: 5min)              │  │
│   └────────────────────┬─────────────────────────────┘  │
│                        │ cache miss                     │
│   ┌────────────────────▼─────────────────────────────┐  │
│   │           analyzer.py (asyncio.gather)           │  │
│   │                                                  │  │
│   │  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │  │
│   │  │investment│ │commit_   │ │  pr_merge_rate   │ │  │
│   │  │  (D0/D1/ │ │ trend   │ │  pr_backlog      │ │  │
│   │  │   D2)    │ │         │ │                  │ │  │
│   │  └──────────┘ └──────────┘ └──────────────────┘ │  │
│   │  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │  │
│   │  │ issue_   │ │ active_  │ │  stale_items     │ │  │
│   │  │ backlog  │ │maintain- │ │                  │ │  │
│   │  │          │ │  ers     │ │                  │ │  │
│   │  └──────────┘ └──────────┘ └──────────────────┘ │  │
│   └────────────────────┬─────────────────────────────┘  │
└───────────────────────│─────────────────────────────────┘
                        │ httpx async requests
┌───────────────────────▼─────────────────────────────────┐
│              GitHub REST API v3                          │
│   /commits   /pulls   /issues   /repos   /contributors  │
└─────────────────────────────────────────────────────────┘
```

---

## 🧩 Modules / Components Description

### Frontend (React)

| Component | File | Purpose |
|-----------|------|---------|
| `App.js` | `frontend/src/App.js` | Root component, state management, analysis trigger |
| `TokenBanner` | inside `App.js` | Displays active GitHub token, allows switching |
| `RepoAutocomplete` | inside `App.js` | Live repo search dropdown for a given owner |
| `FunnelChart` | inside `App.js` | Custom D0→D1→D2 contributor funnel visualization |
| `StaleList` | inside `App.js` | Expandable list of stale PRs / issues |
| `CompareView` | `components/compare.js` | Side-by-side repo comparison |
| `RepoHeader` | `components/repo.js` | Repo metadata header card |
| `Card` | `components/card.js` | Generic metric card |
| `ChartWrapper` | `components/chart.js` | Chart.js wrapper with title |
| `Timeline` | `components/timeline.js` | Contributor activity timeline |

### Backend (FastAPI)

| Module | File | Purpose |
|--------|------|---------|
| Server | `server.py` | API routes, CORS, TTL cache |
| Config | `config.py` | GitHub token management (single / multi-key) |
| Analyzer | `analyzer.py` | Orchestrates all metrics via `asyncio.gather` |
| Contributor Engagement | `number_of_contributions.py` | D0/D1/D2 classification + conversion rate |
| Commit Trend | `commit_trend.py` | Weekly commit counts over time window |
| PR Metrics | `pr_merge_rate.py` | Merge rate, avg merge time, open/closed PRs |
| Issue Backlog | `issue_backlog.py` | Open issues, closure rate, backlog ratio |
| Active Maintainers | `active_maintainers.py` | Contributors active within time window |
| Last Commit | `time_of_last_commit.py` | Most recent commit date + days since |
| Stale Items | `stale_items.py` | PRs and issues inactive for 30+ days |
