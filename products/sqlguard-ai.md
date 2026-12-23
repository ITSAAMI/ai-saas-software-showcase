# SQLGuard AI — AI-Powered Defensive Cybersecurity & Static Code Analysis (SAST) SaaS

> **Live Web Application:** [https://sqlguard-ai.vercel.app](https://sqlguard-ai.vercel.app)  
> **Category:** Defensive Cybersecurity · Application Security (AppSec) · DevSecOps · AI SaaS  
> **Platforms:** Web Portal (React 19) + Mobile App (iOS & Android via Expo React Native) + REST API (FastAPI)

---

## Executive Overview

**SQLGuard AI** is a full-stack, strictly defensive cybersecurity platform engineered for developers, startups, IT managers, and Security Operations (SOC) teams. It combines **non-intrusive passive website security posture auditing** with **non-executing multi-language static source code analysis (SAST)** and an **evidence-grounded AI security analyst** — all connected to a single FastAPI + PostgreSQL backend serving both web and mobile clients.

---

## Key Capabilities

### 1. Passive Website Security Posture Auditing
- SSRF-protected passive HTTP/TLS inspection (zero active exploitation, payload fuzzing, or intrusive scanning).
- Audits HTTPS/TLS configuration, `Strict-Transport-Security` (HSTS), `Content-Security-Policy` (CSP), `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, CORS misconfigurations, and cookie security flags (`HttpOnly`, `Secure`, `SameSite`).

### 2. Multi-Language Static Source Code Analysis (SAST)
- Scans source code safely without ever executing uploaded files.
- Detects **SQL Injection (CWE-89)**, hardcoded secrets, API keys, and unsafe sinks across **Python, JavaScript, TypeScript, PHP, Java, and SQL**.
- Powered by **Bandit**, customizable **Semgrep YAML rules**, built-in AST/regex inspection, and **ZIP Slip** archive sanitization.

### 3. Evidence-Grounded Multi-LLM AI Security Analyst
- Provider-independent AI engine supporting **Google Gemini**, **Groq**, **OpenRouter**, **OpenAI**, and OpenAI-compatible APIs.
- Includes a transparent deterministic rule-based fallback (`deterministic-rule-analyst`) to ensure findings are strictly backed by verifiable evidence with zero fabricated vulnerabilities.

### 4. Executive PDF Reports & SOC Operations Workflow
- Auto-generates board-ready **Executive PDF Reports** (ReportLab + Matplotlib) featuring security grades, severity charts, technical evidence, and prioritized remediation roadmaps.
- Full RBAC workflows (**Client**, **Security Analyst**, **Admin**), JWT access/refresh sessions, HttpOnly cookies, CSRF double-submit protection, sliding-window rate limiting, SMTP email verification, and complete audit logging.

---

## Architecture & Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python, FastAPI, SQLAlchemy, PostgreSQL / Supabase, Pytest |
| **Web Frontend** | React 19, TypeScript, Tailwind CSS v4, Vercel |
| **Mobile App** | Expo React Native, TypeScript, NativeWind |
| **Security & Reporting** | Bandit, Semgrep, Custom AST/Regex SAST, ReportLab, Matplotlib |
| **AI Integrations** | Gemini, Groq, OpenRouter, OpenAI, Deterministic Rule Fallback |

---

## Ideal Use Cases
- **SaaS & Web Agencies:** Pre-release passive security posture checks and source code hygiene audits.
- **Universities & DevSecOps Teams:** Teaching secure coding practices and inspecting SQLi / secret leakage.
- **Independent Security Consultants:** Delivering branded PDF audit reports and managing client security engagements.

---

## Request a Demo or Enterprise License
- **Live Preview:** [https://sqlguard-ai.vercel.app](https://sqlguard-ai.vercel.app)
- **WhatsApp:** [Inquire about SQLGuard AI](https://wa.me/923119899940?text=Assalam-o-Alaikum!%20I%20would%20like%20a%20demo%20and%20licensing%20info%20for%20SQLGuard%20AI.)
- **Email:** [itsaami42@gmail.com](mailto:itsaami42@gmail.com)
- **Back to Catalog:** [Main Showcase README](../README.md)
