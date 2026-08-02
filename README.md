# ATS for Candidates | Full-Stack Career Management Workspace

> A candidate-centric Applicant Tracking System (ATS) designed to streamline job application management, track interview pipelines, isolate candidate data, and leverage AI to generate tailored application materials.

---

## 🛠️ Tech Stack & Tooling

### **Frontend**
* **Framework:** React.js (TypeScript)
* **Authentication & Routing:** Clerk Auth (JWTs, Session Token Invalidation, Custom Route Guards)
* **Deployment:** Vercel

### **Backend**
* **Runtime / Framework:** Python (FastAPI / Flask)
* **AI Engine:** Anthropic Claude API (Contextual Prompt Engineering & Generative Workflows)
* **Deployment:** Render

### **Code Quality, Testing & CI/CD**
* **Linters & Formatters:** Prettier (Frontend), Ruff (Backend)
* **Agile & Collaboration:** Jira, Discord, GitHub Actions (Automated Lint, Build, and Unit Test Gates)

---

## 👤 My Specific Contributions & Leadership

Across three development sprints, I owned key authentication workflows, data security and route protection layers, full-stack state/ownership features, AI usage guidelines, and sprint presentations:

### **Sprint 1: Security Foundation, AI Standards & Auth Rules**
* **AI Prompting Standards (`S1-004`):** Authored the team’s AI Context Engineering document establishing strict operational standards and guidelines for leveraging the Anthropic Claude API across backend features.
* **Environment Configuration (`S1-009`):** Architected multi-environment setups, configuring decoupled `.env` structures for both frontend React and Python backend services.
* **Session Invalidation & Route Security (`S1-012`, `S1-014`):** Engineered custom session invalidation on logout, token verification logic, and built `authenticate.tsx`—a high-order route-guard component enforcing strict authentication across protected frontend paths.

### **Sprint 2: Cross-User Authorization & Full-Stack Security Hardening**
* **Server-Side Data Ownership (`S2-015`):** Hardened Python backend routes (`jobs.py`) to restrict job deletion strictly by resource ownership, ensuring cross-user data isolation and backend-enforced security.
* **Dashboard & Profile Auth Integration:** Updated state and session handling in `dashboard.tsx` and `profile.tsx` to handle authentication handoffs cleanly.
* **Branch Management & CI Resolution:** Resolved complex merge conflicts and CI linting/formatting checks following major authentication updates from teammates; successfully merged cross-functional branches to `main`.
* **Sprint Presentation Lead:** Presented the Sprint 2 release live during Demo Day, running the live application directly from my machine after troubleshooting and stabilising database connectivity issues.

### **Sprint 3: AI Job-Context Features & Research Tools**
* **Company Research Notes (`S3-012`):** Implemented persistence logic for saving AI-generated company research directly to job records.
* **Interview Preparation Notes (`S3-013`):** Developed the interactive Interview Preparation Notes UI section within the Job Detail workspace, enabling candidates to organise structured prep notes directly inside individual application contexts.

---

## ✨ Core Product Features

### 🎯 Application Tracking & Pipeline Management
* **Kanban & List Views:** Move job applications through stages (`Interested` ➔ `Applied` ➔ `Interview` ➔ `Offer` ➔ `Rejected` / `Archived`).
* **Strict State Machines:** Rule-enforced forward stage transitions, warning modals for non-standard overrides, and timestamped audit logs.
* **Instant Filtering & Search:** Rapid query execution across titles, companies, locations, and deadline states.

### 🤖 AI-Powered Career Workflows
* **Claude API Integration:** Ingests candidate profile context and job descriptions to draft customised resumes and cover letters.
* **Company Research & Interview Prep:** Structured notes engine powered by Claude API to streamline pre-interview company research.

### 🔐 Multi-Tenant Security & Guardrails
* **Server-Side Ownership Enforcement:** Authorisation checked at the API level—preventing horizontal access escalation.
* **Automated CI/CD Quality Gates:** All Pull Requests require passing status for Ruff, Prettier, and automated pytest/Jest suites before merging to `main`.

---
