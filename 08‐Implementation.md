# Implementation

## 🔗 Repository Link
**https://github.com/dashcodingmust/ConversionRateCHAOSS2**

---

## 🚀 Project Setup

### Prerequisites
- Python 3.11.9+
- Node.js 18+
- A GitHub Personal Access Token (optional but recommended)

### 1. Clone the Repository
```bash
git clone https://github.com/dashcodingmust/ConversionRateCHAOSS2.git
cd ConversionRateCHAOSS2
```

### 2. Backend Setup
```bash
cd backend/src
cp .env.example .env
# Edit .env and add your GitHub token
pip install -r ../../requirements.txt
uvicorn server:app --reload --port 8000
```

### 3. Frontend Setup
```bash
cd frontend
npm install --legacy-peer-deps
npm start
# Opens on http://localhost:3000
```

---

## 📁 Code Structure

```
ConversionRateCHAOSS/
├── backend/
│   └── src/
│       ├── server.py                 # FastAPI app, routes, CORS, cache
│       ├── config.py                 # GitHub token management
│       ├── analyzer.py               # Async metric orchestrator
│       ├── number_of_contributions.py # D0/D1/D2 classification
│       ├── commit_trend.py           # Weekly commit trend
│       ├── pr_merge_rate.py          # PR metrics + backlog
│       ├── issue_backlog.py          # Issue metrics
│       ├── active_maintainers.py     # Active contributor count
│       ├── time_of_last_commit.py    # Last commit info
│       ├── stale_items.py            # Stale PR/issue detection
│       └── .env.example              # Environment variable template
├── frontend/
│   ├── public/
│   └── src/
│       ├── App.js                    # Root component + all main logic
│       ├── App.css                   # Styles
│       ├── components/
│       │   ├── card.js               # Metric card component
│       │   ├── repo.js               # Repo header component
│       │   ├── compare.js            # Side-by-side compare view
│       │   ├── section.js            # Section wrapper
│       │   ├── chart.js              # Chart wrapper
│       │   └── timeline.js           # Activity timeline
│       └── utils/
│           └── health.js             # Health score calculator
└── requirements.txt                  # Python dependencies
```

---

## 🔑 Key Code Snippets

### Async Metric Orchestration (`analyzer.py`)
All 8 metrics are fetched in parallel, dramatically reducing response time:
```python
async def analyze_repo(owner, repo, threshold, days=90):
    results = await asyncio.gather(
        investment(owner, repo, threshold),
        commit_trend(owner, repo, days),
        pr_metrics(owner, repo, days),
        pr_backlog(owner, repo, days),
        issue_backlog(owner, repo, days),
        active_maintainers(owner, repo, days),
        last_commit_time(owner, repo),
        stale_items(owner, repo, days),
        return_exceptions=True,  # never crash if one metric fails
    )
```

### Multi-Token GitHub API Support (`config.py`)
```python
# Single token
GITHUB_TOKEN=ghp_yourtoken

# Multiple named tokens (set as JSON env var)
GITHUB_TOKENS_JSON={"Alice": "ghp_xxx", "Bob": "ghp_yyy"}
```

### TTL Cache (`server.py`)
```python
_cache: dict = {}
ANALYZE_TTL = int(os.getenv("ANALYZE_CACHE_TTL", 3600))  # 1 hour
REPOS_TTL   = int(os.getenv("REPOS_CACHE_TTL",   300))   # 5 minutes
```

### Frontend API Base URL (`App.js`, `compare.js`)
```javascript
const API = process.env.REACT_APP_API_URL || "http://127.0.0.1:8000";
```

---

## ☁️ Deployment

### Backend — Render
- **Root Directory:** *(blank)*
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `bash -c 'cd /opt/render/project/src/backend/src && uvicorn server:app --host 0.0.0.0 --port $PORT'`
- **Environment Variables:**
  - `PYTHON_VERSION` = `3.11.9`
  - `GITHUB_TOKENS_JSON` = `{"Name": "ghp_token"}`
  - `ALLOWED_ORIGINS` = `https://your-app.vercel.app`

### Frontend — Vercel
- **Root Directory:** `frontend`
- **Install Command:** `npm install --legacy-peer-deps`
- **Build Command:** `npm run build`
- **Environment Variables:**
  - `REACT_APP_API_URL` = `https://your-backend.onrender.com`
  - `CI` = `false`
