# Challenges & Limitations

## 🧱 Problems Faced During Development

### 1. Python Version Compatibility on Render
**Problem:** Render defaulted to Python 3.14, but `pydantic-core` requires Rust/Cargo to compile from source on unsupported versions, causing build failures.  
**Solution:** Pinned Python to 3.11.9 via the `PYTHON_VERSION` environment variable on Render.

### 2. Module Import Errors on Render
**Problem:** FastAPI couldn't find local modules (`config`, `analyzer`, etc.) because uvicorn was launched from the wrong working directory.  
**Solution:** Used `cd` in the start command to explicitly set the working directory before launching uvicorn:
```bash
bash -c 'cd /opt/render/project/src/backend/src && uvicorn server:app --host 0.0.0.0 --port $PORT'
```

### 3. CORS Errors After Deployment
**Problem:** The frontend on Vercel was blocked from calling the backend on Render due to CORS policy — the backend only allowed `localhost:3000`.  
**Solution:** Added `ALLOWED_ORIGINS` environment variable on Render pointing to the Vercel deployment URL.

### 4. Hardcoded API URLs
**Problem:** All API calls in the frontend used `http://127.0.0.1:8000`, which breaks in production.  
**Solution:** Introduced `REACT_APP_API_URL` environment variable and replaced all hardcoded URLs with `${API}/endpoint`.

### 5. npm Peer Dependency Conflict
**Problem:** `react-gauge-chart` declared peer dependencies incompatible with React 19, causing `npm install` to fail on Vercel.  
**Solution:** Used `npm install --legacy-peer-deps` as the install command.

### 6. ESLint Treating Warnings as Errors
**Problem:** Vercel sets `CI=true` by default, causing ESLint warnings (unused variables, missing `useEffect` dependencies) to fail the build.  
**Solution:** Set `CI=false` as an environment variable on Vercel.

### 7. GitHub API Rate Limiting
**Problem:** Without authentication, GitHub limits requests to 60/hour — not enough for analyzing active repositories.  
**Solution:** Built multi-token support allowing users to register named GitHub tokens and switch between them in the UI.

---

## ⚠️ Limitations of the System

- **Public repos only** — GitHub REST API requires OAuth for private repositories; this is not implemented
- **No data persistence** — the in-memory cache resets every time the server restarts (Render free tier spins down after 15 minutes of inactivity)
- **Rate limit dependency** — heavy usage across many users can exhaust GitHub API quota even with tokens
- **Pagination limits** — some endpoints fetch up to 100 items per page; very large repos may have incomplete data
- **No historical comparison** — metrics reflect the current snapshot; there's no way to compare health over multiple points in time
- **Single-instance cache** — if scaled horizontally, each instance has a separate cache (not an issue on the free tier)
- **Contributor count approximation** — GitHub's contributor API endpoint may undercount contributors for very large repositories
