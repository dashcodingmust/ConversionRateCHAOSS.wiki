# Results & Output

## 📸 Screenshots

> **Add your screenshots here after deployment.**
> Upload images to your GitHub Wiki via the web interface: go to your Wiki page → Edit → drag and drop images.

### Dashboard — Main View
*Screenshot: Full dashboard showing health score, PR metrics, commit trend chart*
```
[Upload screenshot as: dashboard-main.png]
```

### Contributor Funnel (D0 → D1 → D2)
*Screenshot: Funnel chart showing contributor lifecycle distribution*
```
[Upload screenshot as: contributor-funnel.png]
```

### Commit Trend Chart
*Screenshot: Weekly commit trend line chart over 90 days*
```
[Upload screenshot as: commit-trend.png]
```

### Stale Items Tracker
*Screenshot: Stale PRs and issues list with days inactive*
```
[Upload screenshot as: stale-items.png]
```

### Compare View
*Screenshot: Side-by-side repository comparison*
```
[Upload screenshot as: compare-view.png]
```

### Token Switcher
*Screenshot: Multi-token dropdown in the header*
```
[Upload screenshot as: token-switcher.png]
```

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Average API response time (cached) | < 50ms |
| Average API response time (cold, small repo) | 2–5 seconds |
| Average API response time (cold, large repo) | 5–15 seconds |
| Cache TTL — analyze endpoint | 3600 seconds (1 hour) |
| Cache TTL — repos listing | 300 seconds (5 minutes) |
| GitHub API calls saved per cached hit | 8 (one per metric module) |

---

## 🔬 Observations

- **Large repositories** (e.g., `torvalds/linux`, `microsoft/vscode`) have highly skewed D0/D2 ratios — the majority of contributors never return after their first contribution
- **Active projects** with fast PR review times consistently show higher D0→D1 conversion rates
- The **stale items** section is often the most actionable metric for maintainers — even healthy-looking repos can have dozens of forgotten issues
- The **in-memory cache** dramatically improves UX when multiple users analyze the same popular repository

---

## 📋 Sample Output (JSON)

```json
{
  "Contributor Engagement": {
    "conversion_rate": 23,
    "stage_distribution": { "D0": 847, "D1": 156, "D2": 41 }
  },
  "Commit Trend": {
    "labels": ["Week 1", "Week 2", "..."],
    "commit_counts": [45, 52, 38, "..."]
  },
  "PR Metrics": {
    "merge_rate": 78,
    "avg_merge_time_days": 3.2
  },
  "Active Maintainers": 12,
  "Last Commit Time": {
    "last_commit_date": "2026-04-20",
    "days_since_last_commit": 2
  }
}
```
