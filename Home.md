# 📘 Wiki: ConversionRateCHAOSS
## 🏠 Home

ConversionRateCHAOSS is a contributor analytics system inspired by CHAOSS metrics. It helps open-source maintainers understand how effectively new contributors evolve into long-term participants.

The system tracks contributor activity and transforms raw GitHub data into meaningful lifecycle insights, enabling data-driven decisions for improving community engagement.

## ⚙️ Installation
Prerequisites
Python 3.8+
Node.js (v16+ recommended)
## Git
🔹 Backend Setup
`cd backend`
`pip install -r requirements.txt`
`uvicorn main:app --reload`
🔹 Frontend Setup
`cd frontend`
`npm install`
`npm run dev`
## 🚀 Features
📊 Contributor lifecycle tracking (D0 → D1 → D2) 
🔄 Conversion and retention metrics 
📈 Interactive dashboard for visualization 
⚡ Asynchronous data processing pipeline 
🔗 Integration with GitHub REST API 
🧠 Behavioral pattern analysis of contributors 

## 🧩 System Architecture

The system follows an asynchronous pipeline architecture:

The backend built with FastAPI receives analysis requests.
It fetches contributor data from the GitHub REST API.
Pandas processes and structures contributor timelines.
Lifecycle transitions (D0 → D1 → D2) are computed.
Metrics are returned as JSON.
The React frontend visualizes the results.

## 🔄 Workflow
User submits a repository for analysis
Backend asynchronously collects contributor data
Data is cleaned and structured using Pandas
Contributors are categorized into lifecycle stages
Conversion metrics are calculated
Frontend displays insights via charts
## 📊 Conversion Stages

Contributors are categorized based on activity:

D0 (New Contributors)
First 20 contributions
D1 (Active Contributors)
More than 20 contributions
D2 (Core Contributors)
More than a defined threshold of contributions
## 📈 Metrics
Conversion Rate
Conversion Rate= D2 Contributors / D1+D2+D0 Contributors ×100

This metric reflects how many first-time contributors continue contributing beyond initial engagement.

### Retention Insights
Tracks how long contributors stay active
Identifies drop-off points
Helps improve contributor onboarding strategies
### 🛠️ Tech Stack
Backend: Python + FastAPI
Data Processing: Pandas
Frontend: React
Data Source: GitHub REST API
## 📌 Use Cases
Open-source maintainers analyzing contributor growth
Community managers identifying retention issues
Developers studying contribution behavior patterns
Academic research on open-source ecosystems
## ❓ FAQ

Q: What is CHAOSS?
CHAOSS (Community Health Analytics Open Source Software) provides metrics to evaluate open-source community health.

Q: Can thresholds be customized?
Yes, lifecycle thresholds (like D2) can be configured based on project needs.
