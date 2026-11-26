# 🚀 ResolveIQ — AI-Powered Incident Response Agent

<p align="center">
  <strong>An AI incident response agent that learns from production failures using long-term memory and intelligent reasoning.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-FastAPI-blue?logo=fastapi" />
  <img src="https://img.shields.io/badge/Frontend-React.js-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/LLM-Groq-orange" />
  <img src="https://img.shields.io/badge/Memory-Hindsight-purple" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql" />
</p>

## 📌 Overview

**ResolveIQ** is an AI-powered incident response system designed to help software engineers investigate production incidents, identify probable root causes, and recommend resolutions using both current incident data and historical engineering experience.

Traditional incident investigation often requires engineers to manually analyze application logs, investigate database failures, search previous tickets, and identify possible solutions.

ResolveIQ addresses this challenge by combining AI reasoning with persistent long-term memory.

Instead of analyzing every incident from scratch, the agent recalls similar historical incidents, learns from successful resolutions, and uses that knowledge to support future investigations.

**Core idea: Every resolved incident becomes experience for the next incident.**

## 🎯 Problem Statement

Production systems frequently experience:

- HTTP 500 errors and unexpected application failures.
- Database connection timeouts.
- Authentication and authorization failures.
- High latency and performance degradation.
- Infrastructure and service availability issues.

Engineers often spend valuable time investigating problems that may have occurred before.

Previous incident resolutions are valuable, but that knowledge is not always easily accessible when a new failure occurs.

ResolveIQ introduces a memory-driven AI agent that connects current incidents with previously resolved production issues.

## ✨ Key Features

### 1. Incident Monitoring Dashboard
- Centralized incident management dashboard.
- View incident IDs, affected services, severity, and status.
- Track production failures and incident signals.
- Organize incident investigation information.

### 2. Hindsight Long-Term Memory
- Retrieve similar incidents from historical experience.
- Recall previously identified root causes.
- Access successful remediation strategies.
- Retain newly resolved incidents for future investigations.

### 3. Groq-Powered AI Reasoning
- Analyze current incident information.
- Combine current signals with historical context.
- Identify probable root causes.
- Generate actionable remediation recommendations.

### 4. Root Cause Analysis
- Investigate application and database failures.
- Understand possible failure sequences.
- Connect symptoms with previously observed incidents.
- Present investigation results to engineers.

### 5. Intelligent Resolution Recommendations
- Suggest possible remediation steps.
- Use historical successful resolutions as supporting context.
- Help engineers make informed decisions.
- Keep engineers responsible for reviewing and applying fixes.

### 6. Continuous Learning Loop
- Record resolved incident information.
- Store root causes, resolutions, and outcomes.
- Build reusable engineering knowledge.
- Improve future investigations through historical memory.

## 🔄 How ResolveIQ Works

```mermaid
flowchart TD
    A[New Production Incident] --> B[Hindsight Memory Recall]
    B --> C[Retrieve Similar Historical Incidents]
    C --> D[Groq AI Reasoning]
    D --> E[Root Cause Analysis]
    E --> F[Recommended Resolution]
    F --> G[Engineer Reviews and Applies Fix]
    G --> H[Record Incident Outcome]
    H --> I[Hindsight Retain]
    I --> J[Future Incident Knowledge]
    J --> B
```

### Step-by-Step Workflow

1. **Incident Detection:** A production issue such as an HTTP 500 spike or database timeout is identified.
2. **Memory Recall:** Hindsight searches for similar incidents and previous resolutions.
3. **AI Investigation:** Groq analyzes the current incident together with retrieved historical experience.
4. **Root Cause Analysis:** The agent identifies a probable cause and explains its reasoning.
5. **Resolution Recommendation:** The system suggests possible remediation steps.
6. **Engineer Action:** An engineer reviews and applies the appropriate fix.
7. **Memory Retention:** The resolved incident and its outcome are stored in Hindsight.
8. **Continuous Learning:** The newly retained experience can support future investigations.

## 💡 Example: Database Connection Pool Failure

Consider a Payment Service experiencing an increase in HTTP 500 errors.

**Current Incident**

| Signal | Details |
|---|---|
| Service | Payment Service |
| Error | HTTP 500 |
| Exception | ConnectionPoolTimeoutException |
| Issue | Database connection pool saturation |

**Historical Incident Retrieved**

| Signal | Details |
|---|---|
| Previous Service | Payment API |
| Root Cause | Database connection pool exhaustion |
| Previous Resolution | Increased connection pool |
| Configuration Change | 50 → 100 |
| Outcome | Successful |

**ResolveIQ Investigation**

The agent combines the current incident with the historical experience and identifies database connection pool exhaustion as a probable root cause.

**Recommended Actions**

- Review database connection pool utilization.
- Consider increasing the connection pool from 50 to 100, if supported by capacity analysis.
- Restart affected services if appropriate.
- Monitor HTTP 500 rates and database connections.

The engineer reviews the recommendation before applying any production changes.

## 🧠 Hindsight Memory Architecture

Hindsight provides the long-term memory layer that allows ResolveIQ to recall and retain engineering experience.

The system can connect related incident information such as:

```text
Payment Service
      |
      v
HTTP 500 Error
      |
      v
Connection Timeout
      |
      v
Database Connection Pool
      |
      v
Pool Exhaustion
      |
      v
Previous Resolution
      |
      v
Successful Outcome
```

This makes historical incident knowledge available for future investigations instead of treating every production failure as an isolated event.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[React Frontend Dashboard] --> B[FastAPI Backend]
    B --> C[PostgreSQL Database]
    B --> D[Hindsight Memory]
    B --> E[Groq LLM]
    D --> E
    E --> F[AI Incident Investigation]
    F --> G[Root Cause and Recommendations]
    G --> H[Engineer Review]
    H --> I[Resolved Incident]
    I --> D
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| React.js | Engineer-facing dashboard |
| FastAPI | Backend APIs and workflow coordination |
| Python | Agent logic and backend services |
| PostgreSQL | Structured incident information |
| Hindsight | Long-term incident memory |
| Groq | LLM-powered reasoning |

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| AI Reasoning | Groq |
| Agent Memory | Hindsight |
| API Communication | REST APIs |
| Development Tools | Git, GitHub |

## 📂 Project Structure

The following is a suggested structure. Adjust it to match the actual folders in your repository.

```text
ResolveIQ/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── ...
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── services/
│   ├── agents/
│   └── ...
│
├── requirements.txt
├── .env.example
├── README.md
└── ...
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.10+
- Node.js and npm
- PostgreSQL
- Git
- Groq API credentials
- Hindsight configured for your environment

### 1. Clone the Repository

```bash
git clone https://github.com/DaggupatiLeelaNaren/ResolveIQ.git
cd ResolveIQ
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server using the entry point configured in your project:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 4. Environment Configuration

Create a `.env` file in the appropriate backend directory and configure the credentials required by your implementation.

Example configuration:

```env
DATABASE_URL=your_postgresql_connection_string
GROQ_API_KEY=your_groq_api_key
HINDSIGHT_URL=your_hindsight_service_url
```

**Important:** Use the actual environment variable names required by your source code. Never commit API keys, database passwords, or other secrets to GitHub.

## 🔐 Safety and Human Oversight

ResolveIQ is designed as an engineering decision-support system.

- AI-generated root causes are recommendations, not guaranteed diagnoses.
- Engineers should validate suggested fixes against production evidence.
- Potentially destructive production operations should require human approval.
- Historical resolutions should be checked for relevance before reuse.

## 🚀 Future Enhancements

- Integration with real-time application logs and monitoring systems.
- Automated incident detection and correlation.
- Integration with alerting and observability platforms.
- Advanced incident prioritization.
- Incident timeline visualization.
- Automated post-incident reports.
- More comprehensive evaluation of root-cause accuracy and recommendation quality.

## 🎯 Project Objective

The objective of ResolveIQ is to explore how AI agents with persistent memory can improve production incident investigation.

By combining historical experience, AI reasoning, and continuous knowledge retention, the system aims to reduce repetitive investigation work and help engineers make better-informed decisions.

## 👩‍💻 Developer

**Leela Naren Daggupati**

- GitHub: https://github.com/DaggupatiLeelaNaren
- Project Repository: https://github.com/DaggupatiLeelaNaren/ResolveIQ

---

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>

<p align="center">
  <strong>ResolveIQ — Learn from every incident. Resolve the next one smarter.</strong>
</p>
