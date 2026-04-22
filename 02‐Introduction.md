# Introduction

## 📖 Background

Open-source software projects rely heavily on community contributions. Understanding how contributors engage over time — from their first pull request to becoming regular maintainers — is critical for project sustainability. The [CHAOSS project](https://chaoss.community/) (Community Health Analytics in Open Source Software) defines standardized metrics for measuring open-source community health.

ConversionRateCHAOSS applies these principles practically by building a real-time analytics dashboard that pulls live data from the GitHub REST API.

---

## 💡 Motivation

Most GitHub repository metrics tools focus on code quality or CI/CD pipelines. Very few provide visibility into **contributor community health** — specifically:

- How many new contributors does a project attract?
- What percentage of them come back and contribute again?
- At what stage do contributors drop off?

This gap motivated the creation of ConversionRateCHAOSS: a tool that treats contributor engagement as a measurable, trackable funnel — similar to how product teams track user conversion.

---

## 🔍 Existing Systems

| Tool | What it does |
|------|-------------|
| GitHub Insights | Basic traffic and contribution graphs, no lifecycle analysis |
| CHAOSS Augur | Research-grade CHAOSS metrics platform, complex setup |
| Cauldron.io | CHAOSS-based SaaS, limited free tier |
| Orbit.love | Community CRM, paid, not GitHub-native |

---

## ⚠️ Limitations of Existing Systems

- Most require heavy infrastructure setup (databases, Elasticsearch, Kafka)
- SaaS tools are expensive for student/indie use
- No lightweight, deployable tool combining lifecycle stages + health scoring
- Limited real-time interactivity and multi-repo comparison
- No support for switching API tokens dynamically in the UI

---

## ✅ Proposed Solution

ConversionRateCHAOSS is a lightweight, fully deployable web application that:

1. Connects directly to the GitHub REST API (no database required)
2. Classifies contributors into D0/D1/D2 lifecycle stages
3. Computes a composite health score and visualizes it interactively
4. Runs entirely in-memory with TTL caching for performance
5. Can be deployed for free on Render (backend) + Vercel (frontend)
