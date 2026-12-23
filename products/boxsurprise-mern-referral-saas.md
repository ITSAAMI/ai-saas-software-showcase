# BoxSurprise — MERN Stack Referral Network, D3 Genealogy & Commission Management SaaS

> **Live Web Application:** [https://boxsurprise-chi.vercel.app](https://boxsurprise-chi.vercel.app)  
> **Category:** MERN Stack SaaS · Affiliate & Referral Network Platform · FinTech Payouts & Analytics  
> **Tech Stack:** MongoDB (Mongoose), Express.js, React 19, Node.js, TypeScript, Redux Toolkit, Tailwind CSS v4, D3 Genealogy Tree (`react-d3-tree`), Recharts, Sentry

---

## Executive Overview

**BoxSurprise** is a production **MERN Stack (MongoDB, Express.js, React 19, Node.js)** and **TypeScript** web application designed for referral marketing networks, affiliate reward programs, and community membership platforms. It features an interactive visual genealogy tree, automated earning ledgers, payment verification gates, withdrawal request workflows, and a dedicated administrative control center.

---

## Key Capabilities

### 1. Member Dashboard & Interactive D3 Referral Tree
- **Visual Genealogy Explorer:** Interactive, zoomable hierarchy tree built with `react-d3-tree` allowing members to inspect downline referrals, active tiers, and network growth in real time.
- **Earnings & Wallet Ledger:** Live tracking of referral bonuses, confirmed earnings, pending payouts, and historical withdrawal statements charted with **Recharts**.
- **Onboarding & Payment Verification Gate:** Automated route-level gating directs unverified members through payment proof submission before unlocking referral privileges.

### 2. Administrator Finance & Governance Console
- **Payment Proof Verification (`AdminPaymentVerification`):** Review, approve, or reject member onboarding payments with instant role and referral activation.
- **Withdrawal & Payout Processing (`AdminWithdrawls`):** Queue-based payout review, approval tracking, and disbursement auditing.
- **User Management & Analytics (`AdminUsers` & `AdminReports`):** Complete member directory, account status controls, and financial performance reporting.

### 3. Production Security, Auth & Observability
- **Authentication & State:** JWT + `bcrypt` password hashing, cookie parsing, Redux Toolkit (`@reduxjs/toolkit`) state management, and `react-hook-form` validation.
- **Transactional Emails & Monitoring:** Automated password reset and verification emails via **Resend / Nodemailer**, backed by **Sentry** runtime error and performance profiling.

---

## Architecture & Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (React.js)** | React 19, TypeScript, Vite 6, Tailwind CSS v4, Redux Toolkit, React Router v7, Recharts, `react-d3-tree`, Lucide Icons |
| **Backend (Node/Express)** | Node.js, Express.js, TypeScript, JWT, `bcrypt`, `cookie-parser`, CORS |
| **Database** | MongoDB, Mongoose ODM |
| **DevOps & Services** | Vercel, Sentry Profiling, Resend & Nodemailer SMTP, WhatsApp Support Widget |

---

## Request a Demo or White-Label License
- **Live App:** [https://boxsurprise-chi.vercel.app](https://boxsurprise-chi.vercel.app)
- **WhatsApp:** [Inquire about BoxSurprise MERN Platform](https://wa.me/923119899940?text=Assalam-o-Alaikum!%20I%20want%20details%20and%20pricing%20for%20the%20BoxSurprise%20MERN%20Stack%20Referral%20%26%20Affiliate%20Platform.)
- **Email:** [itsaami42@gmail.com](mailto:itsaami42@gmail.com)
- **Back to Catalog:** [Main Showcase README](../README.md)
