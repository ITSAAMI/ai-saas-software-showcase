# SQLGuard AI — Award-Winning AI Defensive Cybersecurity & Static Code Analysis (SAST) SaaS

> **🏆 Hackathon Winner — PKR 150,000+ (1.5 Lac+ Cash Prize & Technical Recognition)**  
> **Live Web Application:** [https://sqlguard-ai.vercel.app](https://sqlguard-ai.vercel.app)  
> **Category:** Defensive Cybersecurity · Application Security (AppSec) · DevSecOps · AI SaaS  
> **Platforms:** Web Portal (`React 19`) + Mobile App (iOS & Android via `Expo React Native`) + Unified REST API (`FastAPI` + `PostgreSQL`)

---

## Hackathon Winner Recognition & Technical Distinction

**SQLGuard AI** earned top **Hackathon Winner honors (PKR 150,000+ / 1.5 Lac+ Cash Prize & Recognition)** for delivering a production-deployed, end-to-end defensive cybersecurity platform across **Web, Mobile, and Cloud REST API** with verifiable engineering rigor:

- **Strictly Defensive & Ethical Security Design:** Performs non-intrusive passive website posture auditing and non-executing static source code analysis (SAST) — never running uploaded code and never emitting active exploit or fuzzing traffic.
- **Zero-Hallucination AI Security Triage:** Pairs a multi-provider LLM security analyst (**Gemini, Groq, OpenRouter, OpenAI**) with a deterministic rule-based fallback (`deterministic-rule-analyst`) so every vulnerability finding is strictly grounded in verifiable AST/header evidence.
- **Full-Stack Cross-Platform Delivery:** Single **FastAPI + SQLAlchemy + PostgreSQL/Supabase** backend simultaneously powering a **React 19 + TypeScript + Tailwind CSS v4** web dashboard and an **Expo React Native + NativeWind** mobile app, verified by **31 passing Pytest test cases**.
- **Enterprise-Ready Governance & Reporting:** One-click **ReportLab + Matplotlib Executive PDF security reports**, human-in-the-loop SOC analyst assignment workflows, JWT + HttpOnly cookie auth, double-submit CSRF protection, sliding-window rate limiting, and immutable audit logs.

---

## Key Capabilities

### 1. Passive Website Security Posture Auditing
- **SSRF-Protected Inspection:** Safe HTTP/TLS posture verification blocking internal/private IP ranges.
- Audits HTTPS/TLS configuration, `Strict-Transport-Security` (HSTS), `Content-Security-Policy` (CSP), `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, CORS misconfigurations, and cookie security flags (`HttpOnly`, `Secure`, `SameSite`).

### 2. Multi-Language Static Source Code Analysis (SAST)
- Scans uploaded files and archives safely (**ZIP Slip** path-traversal sanitization included) without executing untrusted code.
- Detects **SQL Injection (CWE-89)**, hardcoded API keys/secrets, and unsafe sinks across **Python, JavaScript, TypeScript, PHP, Java, and SQL** using **Bandit**, **Semgrep YAML rules**, and built-in multi-language AST/regex analyzers.

### 3. Evidence-Grounded Multi-LLM AI Security Analyst
- Provider-independent AI layer supporting **Google Gemini (Interactions API)**, **Groq**, **OpenRouter**, **OpenAI**, and any OpenAI-compatible endpoint with live Admin Console integration testing.
- Transparent deterministic fallback guarantees uninterrupted, hallucination-free security reporting even in offline or zero-key environments.

### 4. Executive PDF Reports & Human-in-the-Loop SOC Console
- Generates downloadable & mobile-shareable **Executive PDF Reports** with posture scores, severity charts, line-level evidence, and prioritized remediation roadmaps.
- Role-gated **Client**, **Security Analyst**, and **Admin** portals with STARTTLS/SSL SMTP email verification, password recovery, engagement requests, and full audit trails.

---

## Architecture & Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API & Testing** | Python, FastAPI, SQLAlchemy, PostgreSQL / Supabase, 31 Pytest Verification Cases |
| **Web Portal** | React 19, TypeScript, Tailwind CSS v4, Deployed on Vercel |
| **Mobile Application** | Expo React Native, TypeScript, NativeWind (Android & iOS) |
| **Security & PDF Engine** | Bandit, Semgrep, Multi-Language AST/Regex SAST, SSRF & ZIP-Slip Guards, ReportLab, Matplotlib |
| **AI Analyst Layer** | Gemini, Groq, OpenRouter, OpenAI + Deterministic Rule-Analyst Fallback |

---

## Ideal Use Cases
- **SaaS Startups & Software Houses:** Pre-deployment website header/TLS posture checks and automated SAST code reviews.
- **Universities & Cybersecurity Bootcamps:** Teaching defensive AppSec, OWASP/CWE-89 remediation, and secure coding standards.
- **Security Consultants & Managed SOC Teams:** Delivering executive-ready branded PDF security assessments and managing client engagements.

---

## Request a Live Walkthrough or Enterprise License
- **Live Web App:** [https://sqlguard-ai.vercel.app](https://sqlguard-ai.vercel.app)
- **WhatsApp:** [Inquire about SQLGuard AI](https://wa.me/923119899940?text=Assalam-o-Alaikum!%20I%20would%20like%20a%20demo%20and%20licensing%20info%20for%20your%20Hackathon-Winning%20SQLGuard%20AI%20Platform.)
- **Email:** [itsaami42@gmail.com](mailto:itsaami42@gmail.com)
- **Back to Catalog:** [Main Showcase README](../README.md)
