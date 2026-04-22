# Future Scope

## 🚀 Possible Improvements

### Short-term
- **Persistent caching** — Replace in-memory cache with Redis to survive server restarts and support horizontal scaling
- **Export to PDF/CSV** — Allow users to download a health report for a repository
- **Webhook integration** — Auto-refresh metrics when a repository receives a new push or PR
- **More CHAOSS metrics** — Implement Bus Factor, Contributor Absence Factor, Time to First Response

### Medium-term
- **Historical tracking** — Store snapshots over time to show health trends (requires a lightweight database like SQLite or Supabase)
- **Org-level dashboard** — Analyze all repos in a GitHub organization at once with aggregate health score
- **Email/Slack alerts** — Notify maintainers when health score drops below a threshold
- **Custom metric weights** — Let users configure how much each metric contributes to the health score

### Long-term
- **GitLab & Bitbucket support** — Extend the data pipeline to non-GitHub platforms
- **ML-based predictions** — Train a model on historical contributor data to predict which D0 contributors are likely to become D2
- **Gamification layer** — Leaderboards and badges for contributors, encouraging progression through stages
- **Browser extension** — Show health score directly on GitHub repository pages

---

## 🔬 Research Opportunities

- Correlating D0→D1 conversion rate with PR review response time across thousands of repositories
- Studying whether health score correlates with long-term project sustainability
- Comparing CHAOSS metric implementations across different data sources (GitHub vs GitLab vs Gitea)
