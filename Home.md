# ConversionRateCHAOSS

> A contributor conversion analytics system inspired by CHAOSS metrics.

 Team Members:
 * Aditya Prasad (Roll No: 2409084) 
 * Richa Monserate (Roll No: 241088) 
 * Chris Monserate (Roll No: 2407410)
 * Guide / Faculty Name: [Yogesh Jadav]
 * Github repo link https://github.com/dashcodingmust/ConversionRateCHAOSS.git

## 👨‍🏫 Guide / Faculty
[Faculty Name], [Department], [Institution]

## 🏷️ Project Domain
**Web Development · Open Source Analytics · Data Visualization**

---

## 📝 Short Description

ConversionRateCHAOSS is a GitHub repository health and contributor analytics dashboard inspired by CHAOSS community metrics. It fetches contributor activity data (commits, pull requests, issues) from the GitHub REST API, classifies contributors into lifecycle stages (D0 → D1 → D2), and visualizes conversion and retention metrics through an interactive React dashboard — helping maintainers understand how effectively first-time contributors grow into sustained contributors.

---

## ❗ Problem Statement

Open-source project maintainers lack actionable, visual insights into how well their projects convert first-time contributors into long-term ones. Existing tools focus on code metrics but not on community health or contributor lifecycle progression.

---

## 🎯 Objectives

- Measure contributor conversion rates using CHAOSS-inspired lifecycle stages
- Provide real-time GitHub repository health metrics
- Visualize PR merge rates, commit trends, stale items, and issue backlogs
- Enable multi-repository comparison for benchmarking
- Support multiple GitHub API tokens to avoid rate limiting

---

## ✨ Key Features

- **Contributor Funnel** — D0 → D1 → D2 lifecycle classification and conversion rate gauge
- **Health Score** — composite score based on PR rate, commit trend, backlog ratio
- **Commit Trend Chart** — weekly commit activity over configurable time windows (30/60/90/180 days)
- **Stale Items Tracker** — PRs and issues with no activity for 30+ days
- **Repo Autocomplete** — live search across owner's repositories
- **Multi-token Support** — switch between named GitHub API keys in the UI
- **Compare View** — side-by-side repository comparison
- **In-memory TTL Cache** — reduces redundant GitHub API calls

