# TecnoPubli - Intelligent Automation System

**Live Demo**: [tecnopubli.pt](https://tecnopubli.pt)  
**Engineering Contact**: dev@oconnector.tech

---

## 🚀 Executive Summary

TecnoPubli is a high-performance, cost-effective automation platform designed to democratize access to AI-driven customer service for small and medium businesses. Built with a "Serverless First" architecture on Cloudflare Workers, it eliminates infrastructure overhead while providing enterprise-grade reliability.

### Key Features

*   **Zero-Cost AI Inference**: Leveraging local LLM models (Llama 3, Mistral) via Ollama tunnels to bypass expensive token fees.
*   **Whatsapp Automation**: Autonomous connection manager handling 10k+ messages/day without per-message costs.
*   **Intelligent Prospecting**: Automated lead generation pipeline integrating Google Maps API ensuring high-quality data.
*   **Resilient Architecture**: "Fail-safe" design with circuit breakers, automatic retries, and comprehensive monitoring.

---

## 🏗 System Architecture

The system follows a microservices-inspired pattern running on the Edge.

### Core Components

1.  **API Gateway (Cloudflare Worker)**
    *   Central entry point (`src/worker/api.ts`)
    *   Handles routing, rate-limiting, and authentication (JWT).
    *   Orchestrates communication between services.

2.  **Autonomous Agents**
    *   **Observer Agent**: Monitors system health and quota usage.
    *   **Sales Agent**: Manages lead conversation flow and qualification.
    *   **Support Agent**: Handles general inquiries using RAG (Retrieval-Augmented Generation).

3.  **Data Layer**
    *   **D1 (SQLite at Edge)**: Relation data (Campaigns, Leads).
    *   **KV (Key-Value Store)**: High-speed cache for session states and configurations.

---

## 🛠 Tech Stack

| Domain | Technology | Rationale |
| :--- | :--- | :--- |
| **Backend** | TypeScript, Cloudflare Workers | sub-ms latency, zero cold starts. |
| **Frontend** | React, Vite, Tailwind CSS | Performance and modern DX. |
| **Database** | D1 (SQLite), KV | Distributed consistency and speed. |
| **Testing** | Vitest | Fast execution for unit and integration tests. |
| **AI/ML** | Ollama, LangChain | Cost control and data privacy. |

---

## 🔒 Security & Compliance

*   **Secrets Management**: Strict rotation policy, no hardcoded keys.
*   **Data Privacy**: PII redaction defaults in logs.
*   **Access Control**: Role-based access (RBAC) for administrative dashboards.

---

## 📦 Deployment Strategy

We utilize a robust **CI/CD pipeline** (GitHub Actions) ensuring:

1.  **Static Analysis**: Linting and Type Checking on every push.
2.  **Automated Testing**: Unit tests must pass before merge.
3.  **Blue/Green Deployment**: Zero-downtime updates via Cloudflare Channels.

```bash
# Example Deployment
npm run deploy:prod
```

---

*Engineered with precision for scalability and maintainability.*
