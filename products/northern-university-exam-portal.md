# Online University Examination Portal & Secure MCQ Question Bank

> **Category:** Higher Education Technology (EdTech) · Online Assessment System · Exam Engine  
> **Tech Stack:** PHP 8.2, MariaDB / MySQL, Strict 3-Role RBAC (Admin, Teacher, Student), Server-Clock Engine

---

## Executive Overview

The **Online University Examination Portal** is an institutional-grade multiple-choice examination system and structured question bank built in clean, high-performance **PHP 8.2 + MariaDB/MySQL**. Designed for universities, colleges, entry-test academies, and certification bodies, it enforces academic integrity with server-synchronized timers, per-attempt randomization, strict faculty review queues, and permanent audit logs.

---

## Role-Based Capabilities

### Administrator Console
- **Question Bank & Review Queue:** Approve or reject teacher-submitted questions with metadata for topic, difficulty level, and cognitive taxonomy.
- **Flexible Exam Builder:** Hand-pick questions or auto-draw randomized sets by topic and difficulty; assign exams to an entire class or individual students.
- **Scheduling & Timing Controls:** Configure fixed start times or flexible windows, overall exam timers or per-question timers, and controlled result release schedules.
- **Governance & Integrity:** Permanent audit trail, mandatory reason logging for attempt resets, activity signal monitoring, consented camera snapshots, and one-click CSV reporting.

### Faculty / Teacher Portal
- Author and revise questions exclusively for assigned courses; edited rejected questions automatically return to the admin review queue.
- **CSV Bulk Question Import:** Upload large question banks with line-by-line pre-import validation before committing.
- Strict data isolation ensures teachers only access their own courses and authored questions.

### Student Exam Engine
- Clean student dashboard displaying available, upcoming, completed, and archived exams.
- **Anti-Cheating Architecture:** Per-attempt shuffling of both questions and answer choices, optional no-going-back navigation lock, continuous server-side answer auto-saving, and **server-clock timers with automatic submission** when time expires.

---

## Deployment & Licensing
- Runs effortlessly on standard Linux/Windows institutional servers, local university intranets (LAN), VPS, or cPanel hosting with zero heavy framework bloat.
- Available for **institutional white-label licensing** with university branding, custom grading scales, and deployment support.

---

## Request an Institutional Demo
- **WhatsApp:** [Request Exam Portal Demo](https://wa.me/923119899940?text=Assalam-o-Alaikum!%20I%20would%20like%20a%20demo%20of%20the%20Online%20University%20Examination%20Portal.)
- **Email:** [itsaami42@gmail.com](mailto:itsaami42@gmail.com)
- **Back to Catalog:** [Main Showcase README](../README.md)
