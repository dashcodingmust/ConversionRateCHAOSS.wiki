# Technologies Used

## 💻 Programming Languages

| Language | Version | Usage |
|----------|---------|-------|
| Python | 3.11.9 | Backend API, data processing |
| JavaScript (ES6+) | — | Frontend React application |
| Markdown | — | Wiki documentation |

---

## 🧰 Frameworks & Libraries

### Backend
| Library | Version | Purpose |
|---------|---------|---------|
| FastAPI | 0.115.0 | Async REST API framework |
| Uvicorn | 0.30.6 | ASGI server for FastAPI |
| Pydantic | 2.9.2 | Request/response validation |
| httpx | 0.27.2 | Async HTTP client for GitHub API calls |
| python-dotenv | 1.0.1 | Environment variable management |

### Frontend
| Library | Version | Purpose |
|---------|---------|---------|
| React | 19.2.4 | UI component framework |
| axios | 1.13.6 | HTTP client for API requests |
| Chart.js | 4.5.1 | Chart rendering engine |
| react-chartjs-2 | 5.3.1 | React wrapper for Chart.js |
| react-gauge-chart | 0.5.1 | Gauge/donut chart component |
| MUI (Material UI) | 7.3.8 | UI component library |

---

## 🛠️ Tools & Platforms

| Tool | Purpose |
|------|---------|
| Git & GitHub | Version control, source hosting |
| Render | Backend hosting (free tier, Python web service) |
| Vercel | Frontend hosting (free tier, static site) |
| GitHub REST API v3 | Data source for all repository metrics |
| npm | Frontend package management |
| pip | Backend package management |
| VS Code | Development IDE |

---

## 🔑 External APIs

| API | Usage | Rate Limit |
|-----|-------|------------|
| GitHub REST API | Commits, PRs, Issues, Contributors | 60/hr (unauth) · 5000/hr (with token) |

---

## ☁️ Deployment Architecture

```
Frontend  →  Vercel  (free static hosting, global CDN)
Backend   →  Render  (free Python web service, Singapore region)
Data      →  GitHub REST API (no database, fully stateless)
```
