# Akshat Bhatnagar — Engineering Journey

I am a B.Tech Information Technology student at Vardhaman College of Engineering, Hyderabad (expected graduation: 2028).

This repository records how I learn and improve as an engineer: the qualities I am building, real examples from my projects, feedback I received, and what I changed because of that feedback.

## My qualities, with examples

### 1. Curiosity to explore cloud services more and more

I do not stop at only building a website on my laptop. I explore how real cloud services work, compare options, and learn their cost and limits before using them.

**Example — Muhurat Overflow on AWS:**
I explored and used AWS Amplify for hosting, API Gateway for the API entry point, Lambda for backend logic, DynamoDB for data, EventBridge for scheduled work, and CloudWatch for logs and alarms. I also set a small budget alert and kept the project under a strict cost cap.

**Example — FogRescue on Microsoft Azure:**
I explored Azure by running FogRescue on an Azure virtual machine with HTTPS, instead of only using a simple hosting platform. This helped me understand servers, deployment, restart, logs, and cost control in a real setup.

**Resume line:**
> Curious cloud learner with hands-on experience exploring AWS (Amplify, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch) and Microsoft Azure (VM deployment with HTTPS), with strong focus on cost limits and budgets.

### 2. Improving database design based on comments and reviews

I take review comments seriously. When a reviewer points out a weak design, I study the problem, redesign it, test the new design, and migrate safely instead of ignoring the feedback.

**Example — Muhurat Overflow database redesign:**
The first design stored the full app state as one JSON snapshot in one DynamoDB item. Reviews pointed out that this is risky at scale because one DynamoDB item has a 400 KB limit.

Based on that feedback, I redesigned it step by step:

- Separate records for users, vendors, pools, bookings, payments, payouts, sessions, OTP, audit, and verification.
- A stored verification pipeline with checklist steps, so approval is blocked until required checks pass.
- Safe dual-mode migration: the old snapshot stayed as the source of truth while new entity rows were written and verified.
- Privacy-aware storage: phone numbers in entity rows are kept as hash + last 4 digits, and verification evidence is masked.

156 production entity rows were verified live in dual mode, while the snapshot remained the safe source of truth. GSI and TTL improvements are planned next and are not claimed as done.

**Resume line:**
> Improved DynamoDB design from review feedback by moving from a single JSON snapshot to separate entity records with a verification pipeline and safe dual-mode migration, verified with automated tests.

### 3. Taking feedback and fixing real problems

I ask for reviews, compare outside suggestions with my cost, deadline, and project rules, and then implement the fixes that are correct.

**Example:** Outside audits of Muhurat Overflow and FogRescue pointed out UI, payment-flow, trust, and production-readiness issues. I fixed the valid points, re-tested the live flows, and kept honest labels for parts that were manual or simulated.

**Resume line:**
> Actively uses code and product reviews to find bugs, improve UX, and raise production readiness, then verifies fixes with automated and live-user testing.

### 4. Production and real-user testing mindset

I do not call a feature done only because code is written. I test it like a real user: sign-up, login, buttons, mobile view, light/dark mode, wrong inputs, and cross-account safety.

**Example:** FogRescue was tested for cross-account case isolation and phone-number privacy. Muhurat Overflow pool, route timing, consent, payment labels, and call/WhatsApp flows were tested end to end.

**Resume line:**
> Strong production mindset: tests complete user flows, edge cases, privacy, and cross-account isolation before calling a feature ready.

### 5. Cost-aware engineering

I check the price before creating cloud resources, set a maximum limit, and stop idle services to save money.

**Example:** Muhurat Overflow was built under a US$1 AWS target with budget alerts. FogRescue on Azure was kept under a US$7/month credit cap. An idle Railway deployment was stopped while keeping its data for restart.

**Resume line:**
> Cost-aware cloud developer who plans budgets, alarms, and stop conditions before deploying, and prefers free or low-cost alternatives when they are safe.

### 6. Security and privacy by design

I think about who can see data, who can change data, and what should never be stored or shown.

**Example:** Role-based access for salon, artist, and admin users; masked verification evidence; phone hash + last 4 digits in new entity rows; cross-account isolation in FogRescue; secrets entered only by me on provider pages, never shared in chat or code.

**Resume line:**
> Security-conscious developer with experience in authentication, role-based access control, privacy masking, and cross-account data isolation.

### 7. Honest labelling

I clearly label what is live, what is manual, what is simulated, and what is still pending. I do not claim a feature is fully automatic when a provider key, KYC, or live test is still missing.

**Example:** Manual UPI verification is labelled as manual pilot verification, not KYC. Payment simulation is labelled as simulation. AI features that are off are labelled with their local fallback.

**Resume line:**
> Honest and transparent builder who clearly separates live, manual, simulated, and pending features in product UI and documentation.

### 8. Persistence and end-to-end ownership

I build complete products solo, from idea and design to backend, database, deployment, testing, documentation, and user outreach.

**Example:** Muhurat Overflow for Winter Hacks, FogRescue for fog-disrupted air passengers in India, and SentinelTrace for AI-agent traffic detection.

**Resume line:**
> Solo end-to-end builder who takes products from idea to deployed, tested, and documented systems.

## Projects connected to this journey

- **Muhurat Overflow** — salons pool extra party-makeup bookings to a 6/6 threshold, then a staggered artist route, money split, and reject failover. Built on AWS.
- **FogRescue** — helps Indian air passengers understand fog-disruption rights and build evidence-backed cases. Running on Azure.
- **SentinelTrace** — AI-agent traffic detection system, also submitted as an IEEE SANKALP 2027 paper.

## What I am learning next

- DynamoDB GSIs, TTL, and full entity-mode cutover after safe verification.
- Better cloud monitoring, backups, and alerts.
- Payment and OTP provider integration with proper KYC and live testing.
- More AWS and Azure services through small, cost-capped experiments.
