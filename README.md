> 🔒 **Note:** The source code for MyLeads AI is proprietary and hosted in a private repository to protect Intellectual Property (IP) and maintain strict security standards. This repository serves as an architectural overview and technical showcase of the platform.
>
> 🌐 **Live SaaS Domain:** [https://my-leads.app](https://my-leads.app)

# MyLeads AI 🛡️ (formerly LeadFlow)

**Secure-by-Design Full-Stack SaaS Platform: Your 24/7 AI Sales Agent.**

MyLeads AI is a next-generation CRM & AI Agent platform engineered with a **Security-First mindset**. It demonstrates a robust DevSecOps pipeline, utilizing a **Zero Trust** network architecture and **React Server Components (RSC)** to eliminate external attack surfaces while providing a modern, high-performance user experience.

The system features a **Hybrid AI Engine** combining **Local Privacy-First Processing** (Faster-Whisper) with Cloud Intelligence (Gemini 2.0 Flash) to automate customer inquiries, maintain conversational memory, process inbound leads from social media within 5 seconds (**Speed-to-Lead**), execute targeted voice-to-action broadcasts, and manage communications natively via the **Official WhatsApp Cloud API** and **Twilio**.

---

## 🏗️ Security Architecture Overview

The infrastructure creates a "Dark Server" environment. The production server exposes **zero** inbound ports (`0.0.0.0/0`) to the public internet. All ingress traffic is tunneled and inspected via Cloudflare's Edge Network to the Next.js Frontend.

The architecture leverages **Next.js 14 App Router**, where the Frontend Server talks directly to the Backend API through an **Envoy Proxy**, reducing client-side latency and exposure. Container lifecycles are strictly managed via user-space **Systemd** on Red Hat Enterprise Linux (RHEL).

```mermaid
graph TD
    Attacker[⛔ Internet Scanners] -.->|Blocked: No Open Ports| FW[AWS Security Group]
    
    User((Authorized User)) -->|HTTPS / mTLS| CF[Cloudflare Edge WAF & Access]
    GitHub((GitHub Actions)) -->|Short-lived IAM Tokens| ECR[(AWS ECR)]
    
    CF -->|Encrypted Tunnel: Argo| Cloudflared[cloudflared Container]
    
    subgraph "Production Environment: RHEL 10.1 / Hardened"
        direction TB
        Cloudflared -->|localhost:3000| Frontend
        
        subgraph "App Stack: Rootless Podman + Systemd"
            Frontend[Next.js 14 Server RSC]
            Envoy[Envoy Proxy + WASM DLP]
            Backend[FastAPI Service]
            
            Frontend <-->|Internal Docker Network| Envoy
            Envoy <-->|L7 Egress Inspection| Backend
        end
        
        Backend -.->|FFmpeg Audio Pipeline| Whisper[Local Whisper AI CPU]
        Backend -.->|Storage| DB[(SQLite + Alembic)]
    end

```

---

## 🔐 Key Security & Infrastructure Implementations

### 1. WASM Data Loss Prevention (DLP) Firewall & Zero Trust

* **Egress Redaction:** A custom Rust-compiled WebAssembly (WASM) filter runs directly inside the Envoy proxy. It uses a strict "Fail-Closed" architecture to inspect outbound JSON payloads and redact sensitive credentials (Passwords, Internal Tokens) in real-time, completely preventing App-Layer Information Disclosure (Data Bleed).
* **Attack Surface Reduction:** SSH and HTTP ports (22, 80, 443) are blocked at the AWS Security Group level.
* **Identity-Aware Proxy (IAP):** SSH access is proxied via `cloudflared`.
* **Cloudflare-Aware Rate Limiting:** A custom `slowapi` implementation correctly identifies the true client IP behind Cloudflare to prevent Brute Force attacks.
* **Audit Logging:** Database-backed tracking of sensitive user actions via an internal `audit_service` for strict compliance and debugging.

### 2. Privacy-First Edge AI Processing

* **Local Audio Transcription:** Sensitive coaching sessions and voice notes are processed entirely on the EC2 server using a locally hosted Faster-Whisper CTranslate2 model and natively compiled FFmpeg. Audio data is never sent to third-party APIs.

### 3. Database Integrity & Reliability

* **Dead Letter Queue (DLQ):** Webhook processing is wrapped in transactional safety. Failed payloads (e.g., due to AI API timeouts) are automatically routed to a DLQ for manual recovery, ensuring 0% data loss.
* **Webhook Idempotency Shield:** The inbound leads engine implements an Idempotency Key architecture to silently absorb duplicate webhook payloads (Retry Storms) from Meta and Zapier.
* **Alembic Batch Migrations:** Database schema changes are version-controlled and applied safely via SQLite batch operations, eliminating data-loss risks during CI/CD.

### 4. Secrets Management Strategy

* **AWS Systems Manager (SSM):** Production secrets are stored securely in AWS SSM Parameter Store and injected via `boto3` at runtime (IMDSv2 aware). No `.env` files exist in production.

---

## 🔄 SaaS Workflow & Business Logic

### 1. AI Agents & Agentic Function Calling

* **Autonomous Intelligence:** Powered by Gemini 2.0 Flash, the AI acts as an autonomous agent. It dynamically evaluates conversation context and automatically calls internal functions (Tools) like `check_calendar_availability` or `qualify_lead` when needed.

### 2. Omnichannel Inbox & Smart Human Handoff

* **Smart Human Handoff:** The AI seamlessly detects when a conversation requires human intervention (e.g., angry client or explicitly asking for a human). It automatically mutes itself (`[HANDOFF]`), flags the lead, and allows the business owner to take over.
* **Regional Number Routing:** Dynamic integration with Twilio API to provision localized phone numbers directly from the dashboard.

### 3. Conversational Memory & Voice-to-Action AI

* **Voice-to-Action Broadcasts:** Business owners can send audio notes directly to the system. The local Whisper AI transcribes the audio, parses the intent, matches the target Tags, and automatically executes a targeted WhatsApp broadcast.
* **Stateful AI Interactions:** The backend maintains long-term conversational memory for each lead, preventing the "Goldfish Problem".

### 4. UX, Subscriptions & Analytics

* **Elegant UI/UX:** Built with Tailwind CSS, utilizing `react-hot-toast` for elegant notifications and Skeleton Loaders for premium loading states.
* **Product Analytics:** Integrated with PostHog to track user journeys, feature usage, and conversion funnels.
* **Automated PDF Invoices:** High-performance, on-the-fly generation of Tax Invoices using `fpdf2`, streamed directly to the client memory.
* **Automated Trial Enforcement:** An async `APScheduler` cron job runs nightly (00:00 UTC) to downgrade users whose trials have expired.

---

## 💻 Modern Tech Stack

| Domain | Technologies |
| --- | --- |
| **Frontend** | Next.js 14 (App Router / RSC), TypeScript, Tailwind CSS |
| **Backend** | Python 3.11, FastAPI, Pydantic V2, SQLAlchemy, Alembic |
| **Security Proxy** | Envoy Proxy, WebAssembly (WASM), Rust |
| **AI & Media** | Faster-Whisper (Local), FFmpeg, Google Gemini 2.0 Flash |
| **Infrastructure** | AWS ECR & EC2, Podman (Rootless/Systemd), Cloudflare Zero Trust, RHEL 10.1 |
| **Observability** | Sentry SDK (Real-time Crash Reporting), PostHog, JSON Structured Logging |

---

## 🚀 Local Development & Access

Due to the proprietary nature of this platform, the source code repository is strictly private.

```bash
# Authenticate via GitHub CLI
gh auth login

# Clone the private repository
git clone [https://github.com/shay-mordechai/leadflow-ai.git](https://github.com/shay-mordechai/leadflow-ai.git)

# Start the secure local environment
docker-compose up -d --build

```

---

## 👤 Author

**Shay Mordechai**

* Cloud Security Enthusiast & Full-Stack Developer.
* Passionate about bridging the gap between modern software development, AI automation, and enterprise-grade security architecture.

*Verified Secure Deployment via GitHub Actions. 🟢*
