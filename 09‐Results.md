# Results & Output

## 📸 Screenshots

> Upload images to your GitHub Wiki via the web interface: go to your Wiki page → Edit → drag and drop images.

### Dashboard 
<img width="1919" height="865" alt="Screenshot 2026-04-23 221625" src="https://github.com/user-attachments/assets/5865171c-e70d-405c-be44-ee39c2bfe342" />
<img width="1919" height="845" alt="Screenshot 2026-04-23 221805" src="https://github.com/user-attachments/assets/43c81d59-9147-4036-8382-d7c0500464a3" />
<img width="1919" height="832" alt="Screenshot 2026-04-23 221812" src="https://github.com/user-attachments/assets/fb134838-4148-402b-9b05-47537f653f8f" />
<img width="1914" height="852" alt="Screenshot 2026-04-23 221821" src="https://github.com/user-attachments/assets/bb057408-641e-4ece-8353-414faf6f3093" />
<img width="1908" height="867" alt="Screenshot 2026-04-23 221833" src="https://github.com/user-attachments/assets/0c491faf-4b0b-482a-9ddb-0bd4952dc2b9" />
<img width="1912" height="871" alt="Screenshot 2026-04-23 221844" src="https://github.com/user-attachments/assets/dd53dc3c-3166-45d3-9943-870bd6a735fb" />
<img width="1882" height="867" alt="Screenshot 2026-04-23 221855" src="https://github.com/user-attachments/assets/25428498-d92b-4c76-a68b-b13787618729" />
<img width="1897" height="866" alt="Screenshot 2026-04-23 221907" src="https://github.com/user-attachments/assets/1d6a95a6-2e5c-498f-8869-0067b402e994" />
<img width="1910" height="844" alt="Screenshot 2026-04-23 221914" src="https://github.com/user-attachments/assets/eba035bd-17ab-412a-add2-08a9b4e12348" />

### Compare 
<img width="1913" height="856" alt="Screenshot 2026-04-23 222158" src="https://github.com/user-attachments/assets/fa5dec69-9892-4eeb-bf0c-74a1da15930d" />
<img width="1914" height="877" alt="Screenshot 2026-04-23 222115" src="https://github.com/user-attachments/assets/d2e8f132-9040-4d35-8ebc-30044a8e1e14" />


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
