# Literature Survey

## 📚 Related Work & Research

### 1. CHAOSS Project — Community Health Analytics in Open Source Software
**Source:** https://chaoss.community  
**Summary:** CHAOSS defines standardized metrics for evaluating open-source community health, including contributor activity, diversity, and retention. Their metric definitions (e.g., "New Contributors", "Contributor Absence Factor") directly inspired the D0/D1/D2 lifecycle model used in this project.  
**Key Takeaway:** Standardized metrics enable cross-project comparison; lifecycle classification is more actionable than raw counts.

---

### 2. Coelho et al. — "Identifying Unmaintained Projects in GitHub" (2017)
**Source:** MSR 2017  
**Summary:** Analyzed GitHub activity signals (commit frequency, issue response time, PR merge rate) to classify projects as maintained or abandoned. Found that stale PRs and long issue response times are strong indicators of declining health.  
**Key Takeaway:** Stale item tracking and PR merge rate are reliable proxy metrics for project health — both are implemented in ConversionRateCHAOSS.

---

### 3. Steinmacher et al. — "A Systematic Literature Review on the Barriers Faced by Newcomers to Open Source Software Projects" (2015)
**Source:** Information and Software Technology, Elsevier  
**Summary:** Reviewed 100+ studies on barriers new contributors face: technical complexity, lack of documentation, slow review times. Found that projects with faster PR responses retain more first-time contributors.  
**Key Takeaway:** Conversion from D0 → D1 is directly impacted by PR review velocity — motivating the avg merge time metric.

---

### 4. Opensource.com — "How to measure open source community health"
**Source:** https://opensource.com  
**Summary:** Practical guide covering metrics like bus factor, contributor diversity, and issue closure rate as health indicators for open-source projects.  
**Key Takeaway:** A composite health score (rather than individual metrics) is more useful for maintainers.

---

### 5. GitHub — "The State of the Octoverse" (Annual Reports)
**Source:** https://octoverse.github.com  
**Summary:** Annual data report on GitHub activity patterns — contributor growth rates, project activity distributions, and language trends across millions of repositories.  
**Key Takeaway:** Most repositories follow a power-law contributor distribution; a small number of contributors account for the majority of activity — reflected in the D2 "regular contributor" category.

---

## 🔧 Existing Tools Comparison

| Tool | Lifecycle Stages | Real-time API | Free Tier | Multi-repo Compare | Health Score |
|------|-----------------|---------------|-----------|-------------------|--------------|
| **ConversionRateCHAOSS** | ✅ D0/D1/D2 | ✅ | ✅ | ✅ | ✅ |
| GitHub Insights | ❌ | ✅ | ✅ | ❌ | ❌ |
| CHAOSS Augur | ✅ | ❌ (DB required) | ✅ | ✅ | ❌ |
| Cauldron.io | ✅ | ✅ | Limited | ✅ | ❌ |
| Orbit.love | ✅ | ✅ | ❌ Paid | ✅ | ❌ |
