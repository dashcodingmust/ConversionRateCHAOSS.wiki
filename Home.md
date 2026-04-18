# 📘 Wiki: ConversionRateCHAOSS
## 🏠 Home

ConversionRateCHAOSS is a contributor analytics system inspired by CHAOSS metrics. It helps open-source maintainers understand how effectively new contributors evolve into long-term participants.

The system tracks contributor activity and transforms raw GitHub data into meaningful lifecycle insights, enabling data-driven decisions for improving community engagement.

## ⚙️ Installation
Prerequisites
Python 3.8+
Node.js (v16+ recommended)
## Git
🔹 Backend Setup<br>
`cd backend`<br>
`pip install -r requirements.txt`<br>
`uvicorn main:app --reload`<br>

🔹 Frontend Setup<br>
`cd frontend`<br>
`npm install`<br>
`npm run dev`<br>

## 🚀 Features
📊 Contributor lifecycle tracking (D0 → D1 → D2) <br>
🔄 Conversion and retention metrics <br>
📈 Interactive dashboard for visualization <br>
⚡ Asynchronous data processing pipeline <br>
🔗 Integration with GitHub REST API <br>
🧠 Behavioral pattern analysis of contributors <br>

## 🧩 System Architecture

The system follows an asynchronous pipeline architecture:

The backend built with FastAPI receives analysis requests.<br>
It fetches contributor data from the GitHub REST API.<br>
Pandas processes and structures contributor timelines.<br>
Lifecycle transitions (D0 → D1 → D2) are computed.<br>
Metrics are returned as JSON.<br>
The React frontend visualizes the results.<br>

## 🔄 Workflow
User submits a repository for analysis<br>
Backend asynchronously collects contributor data<br>
Data is cleaned and structured using Pandas<br>
Contributors are categorized into lifecycle stages<br>
Conversion metrics are calculated<br>
Frontend displays insights via charts<br>
## 📊 Conversion Stages

Contributors are categorized based on activity:

D0 (New Contributors): First 20 contributions <br>
D1 (Active Contributors): More than 20 contributions <br>
D2 (Core Contributors): More than a defined threshold of contributions <br>

## 📈 Metrics
Conversion Rate
Conversion Rate= D2 Contributors / D1+D2+D0 Contributors ×100

This metric reflects how many first-time contributors continue contributing beyond initial engagement.

### Retention Insights
Tracks how long contributors stay active<br>
Identifies drop-off points <br>
Helps improve contributor onboarding strategies <br>

### 🛠️ Tech Stack
Backend: Python + FastAPI<br>
Data Processing: Pandas <br>
Frontend: React <br>
Data Source: GitHub REST API <br>

## 📌 Use Cases
Open-source maintainers analyzing contributor growth <br>
Community managers identifying retention issues <br>
Developers studying contribution behavior patterns <br>
Academic research on open-source ecosystems <br>

## ❓ FAQ

Q: What is CHAOSS?
CHAOSS (Community Health Analytics Open Source Software) provides metrics to evaluate open-source community health.

Q: Can thresholds be customized?
Yes, lifecycle thresholds (like D2) can be configured based on project needs.
