# Methodology

## ⚙️ Step-by-Step Working

### 1. User Input
The user enters a GitHub owner (username or org) and selects a repository from the autocomplete dropdown. They set:
- **Threshold** — minimum contributions to reach D2 stage (default: 50)
- **Time Window** — analysis period: 30 / 60 / 90 / 180 days

### 2. Frontend → Backend Request
The React frontend sends a `POST /analyze` request to the FastAPI backend:
```json
{
  "owner": "facebook",
  "repo": "react",
  "threshold": 50,
  "days": 90
}
```

### 3. Cache Check
The backend checks the in-memory TTL cache. If a cached result exists for the same `owner:repo:threshold:days` combination (within 1 hour), it returns immediately without hitting GitHub.

### 4. Async Data Fetching
On cache miss, `analyzer.py` fires all 8 metric modules **simultaneously** using `asyncio.gather()`, minimizing total wait time:

```
asyncio.gather(
    investment(),        # D0/D1/D2 contributor classification
    commit_trend(),      # weekly commit counts
    pr_metrics(),        # merge rate + avg merge time
    pr_backlog(),        # open vs closed PRs
    issue_backlog(),     # open vs closed issues
    active_maintainers(),# contributors active in window
    last_commit_time(),  # most recent commit
    stale_items(),       # PRs/issues inactive 30+ days
)
```

### 5. Contributor Lifecycle Classification

Contributors are fetched from GitHub and classified by total contribution count:

```
D0 — ≤ 20 contributions       (First-timers)
D1 — 21 to threshold           (Occasional contributors)
D2 — > threshold contributions (Regular contributors)

Conversion Rate = ((D1 + D2) / D0) × 100
```

### 6. Health Score Computation

A composite score (0–100) is computed on the frontend using `utils/health.js` based on:
- PR merge rate
- Commit trend (recent vs earlier activity)
- Issue backlog ratio
- Days since last commit
- Active maintainer count

### 7. Response & Visualization
The backend returns structured JSON. The React frontend renders:
- Cards (Health Score, PR Merge Rate, Active Maintainers, etc.)
- Line chart (Weekly Commit Trend)
- Doughnut charts (Conversion Rate Gauge, Merge Rate)
- Custom Funnel chart (D0 → D1 → D2)
- Stale item lists with direct GitHub links

---

## 🔄 Data Flow Diagram

```
User Input
    │
    ▼
React Frontend
    │  POST /analyze {owner, repo, threshold, days}
    ▼
FastAPI Backend
    │
    ├── Cache Hit? ──YES──▶ Return cached JSON
    │
    NO
    │
    ▼
asyncio.gather() ──────────────────────────────────┐
    │                                              │
    ├── GET /repos/{owner}/{repo}/commits          │
    ├── GET /repos/{owner}/{repo}/pulls            │
    ├── GET /repos/{owner}/{repo}/issues           │
    └── GET /repos/{owner}/{repo}/contributors     │
                                                   │
    ◀──────────────────────────────────────────────┘
    │
    ▼
Process with Pandas / Python
    │
    ▼
Structured JSON Response
    │
    ▼
React Charts & Cards
```

---

## 📐 Algorithms Used

### Contributor Classification
```python
def classify(contributions, threshold):
    if contributions <= 20:
        return "D0"
    elif contributions <= threshold:
        return "D1"
    else:
        return "D2"
```

### TTL Cache
```python
def _cache_set(key, data, ttl):
    _cache[key] = {
        "data": data,
        "expires_at": time.time() + ttl
    }

def _cache_get(key):
    entry = _cache.get(key)
    if entry and time.time() < entry["expires_at"]:
        return entry["data"]
    return None  # cache miss
```
