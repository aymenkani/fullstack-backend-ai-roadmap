# Full-Stack, Backend, Cloud & AI Engineering Roadmap (2026)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Open-Source Starters](https://img.shields.io/badge/MIT_Starters-6_Production_Repos-10b981)](#production-open-source-starters-1-click-deploy)
[![Free Courses & Guides](https://img.shields.io/badge/Free_Resources-20%2B_Courses_%26_PDFs-6366f1)](#quick-start-free-starter-pack)

A structured, production-focused learning roadmap from **web & Git fundamentals** to **distributed backend systems, cloud infrastructure, AI/RAG/MCP engineering, and AI-era application security**.

Every stage combines:
- **Actionable engineering checklists** (what you should actually be able to build and debug)
- **Free courses, visual PDF guides, and MIT open-source starters**
- **Optional deep-dive courses, playbooks, and agent skill packs** (clearly labeled as `Free` vs. `Paid`)

---

## Visual Roadmap

```mermaid
flowchart TD
    S1["1. Foundations: Git, Web, JS, React & TypeScript"] --> S2["2. Core Backend APIs: Node.js, Express, NestJS & GraphQL"]
    S2 --> S3["3. Data & Async Systems: PostgreSQL, Redis & Job Queues"]
    S3 --> S4["4. Distributed Systems: Rate Limiting, Events & Webhooks"]
    S4 --> S5["5. Cloud & DevOps: Linux, Docker, Kubernetes, Terraform & AWS/Azure"]
    S5 --> S6["6. AI Engineering: ML, Production RAG, Agents & Remote MCP"]
    S6 --> S7["7. AI-Era Security: Code Auditing, AppSec & Agent Skills"]
    S7 --> S8["8. Senior Craft: Engineering Judgment, System Interviews & Career"]
```

---

## Quick Start: Free Starter Pack

If you want to start right away with **$0 spent**, begin here:

- **Git Under the Hood:** [Git Internals Mastery — 8 Free Visual PDF Guides (120 Pages)](https://aymenkani.gumroad.com/l/git-mastery-course) `(Gumroad Free)`
- **TypeScript:** [TypeScript — From Fundamentals to Advanced Type Systems](https://www.udemy.com/course/typescript-from-fundamentals-to-advanced-type-systems/) `(Udemy Free)`
- **Node.js & REST APIs:** [Node.js Basics: The Core Foundation](https://www.udemy.com/course/nodejs-basics-the-core-foundation/) + [Express.js Fundamentals](https://www.udemy.com/course/expressjs-fundamentals-build-rest-apis-and-dynamic-web-app/) `(Udemy Free)`
- **Distributed Systems:** [Designing Rate Limiting Architecture: 2 Real-World Engineering Challenges](https://aymenkani.gumroad.com/l/rate-limiting-architecture-challenges) `(Gumroad Free)`
- **AI & RAG:** [RAG Architectures Foundation: From Naive Baselines to 2026 Enterprise Engineering](https://aymenkani.gumroad.com/l/lhshm) `(Gumroad Free)`
- **AI-Era Security:** [AI-Era Code Auditing & Cybersecurity (4-Hr Free Guide)](https://aymenkani.gumroad.com/l/ai-era-code-audit) + `npx ai-code-audit-lite scan .` ([GitHub](https://github.com/aymenkani/ai-code-audit-lite)) `(Free / Apache-2.0)`
- **Visual Overview:** [Where to Start — Roadmap for the Modern Developer Masterclass](https://aymenkani.gumroad.com/l/shkosd) `(Gumroad Free)`

---

## Stage 1: Engineering Foundations (Git, Web, JS, React & TypeScript)

### Skills Checklist
- [ ] Understand Git's internal object model (`blob`, `tree`, `commit`, `HEAD`, `reflog`, interactive `rebase`, `bisect`, `worktree`)
- [ ] Explain HTTP/1.1 vs. HTTP/2, TLS, CORS, cookies, sessions, caching headers, and REST semantics
- [ ] Master JavaScript execution model (event loop, microtasks, closures, prototypes, async error handling)
- [ ] Build type-safe applications with strict TypeScript (generics, discriminated unions, narrowing, utility types)
- [ ] Build component-driven frontend UIs with modern React

### Free Resources
- [Git Internals Mastery — 8 Free Visual PDF Guides (120 Pages)](https://aymenkani.gumroad.com/l/git-mastery-course) `(Gumroad Free)`
- [Javascript, Html, css and ReactJs](https://www.udemy.com/course/javascript-html-css-and-reactjs/) `(Udemy Free)`
- [Complete React Js Guide: From Fundamentals to Dynamic Apps](https://www.udemy.com/course/complete-reactjs-guide-from-fundamentals-to-dynamic-apps/) `(Udemy Free)`
- [TypeScript — From Fundamentals to Advanced Type Systems](https://www.udemy.com/course/typescript-from-fundamentals-to-advanced-type-systems/) `(Udemy Free)`
- [(~2 Hrs) 20 Developer Tools You Should Know in 2026](https://aymenkani.gumroad.com/l/20-developer-tools-you-should-know) `(Gumroad Free)`
- [Learn to Code with AI Without Becoming Dependent on It](https://aymenkani.gumroad.com/l/code-with-ai-without-becoming-dependent-on-it) `(Gumroad Free)`
- [Rust for Architects — Learn Rust Software Architecture and Syntax](https://aymenkani.gumroad.com/l/rust) `(Gumroad Free)`

### Deep-Dive Courses & Playbooks
- [Web Development Bootcamp: Build 11 Professional Projects](https://www.udemy.com/course/learn-javascript-css-and-html-with-practical-projects/) `(Udemy Paid)`
- [JavaScript Internals Mastery — Understand How JavaScript Really Works](https://aymenkani.gumroad.com/l/javascript-course) `(Gumroad Paid)`
- [Web & HTTP Mastery — Understand the Web, Build Secure & High-Performance APIs](https://aymenkani.gumroad.com/l/web-and-http-mastery-course) `(Gumroad Paid)`
- [TypeScript Mastery — From Fundamentals to Advanced Type Systems](https://aymenkani.gumroad.com/l/typescript-course-mastery) `(Gumroad Paid)`
- [Enterprise TypeScript Course: Architecture, Patterns, and AI Code Review](https://aymenkani.gumroad.com/l/toqguk) `(Gumroad Paid)`
- [TypeScript and Rust: Design Patterns and Architecture](https://www.udemy.com/course/typescript-and-rust-design-patterns-and-architecture/) `(Udemy Paid)`
- [Git, Web, TypeScript, Rust & AI: The Developer Bundle](https://www.udemy.com/course/modern-software-engineering-web-typescript-rust-ai/) `(Udemy Paid)`
- [Modern Developer Foundations Bundle (7 Hrs)](https://aymenkani.gumroad.com/l/developer-foundation) `(Gumroad Bundle)`

---

## Stage 2: Core Backend Engineering & APIs (Node.js, Express, NestJS, GraphQL & Testing)

### Skills Checklist
- [ ] Build stateless REST & GraphQL APIs with strict input validation, structured logging, and graceful shutdown (`SIGTERM`)
- [ ] Implement JWT rotation, OAuth 2.1, RBAC, and constant-time secret/signature verification
- [ ] Handle payments and external webhooks safely (idempotency keys, HMAC verification, replay protection)
- [ ] Write unit, integration, and contract tests that catch regressions in CI
- [ ] Profile Node.js event-loop lag, memory leaks, and CPU bottlenecks before scaling hardware

### Free Resources
- [Node.js Basics: The Core Foundation](https://www.udemy.com/course/nodejs-basics-the-core-foundation/) `(Udemy Free)`
- [APIs and Web Mechanics: Build a Native Node.js API](https://www.udemy.com/course/apis-and-web-mechanics-build-a-native-nodejs-api/) `(Udemy Free)`
- [Express.js Fundamentals: Build REST APIs and Dynamic Web App](https://www.udemy.com/course/expressjs-fundamentals-build-rest-apis-and-dynamic-web-app/) `(Udemy Free)`
- [Shop-App Complete Project Source](https://aymenkani.gumroad.com/l/udemy-updates-for-nodejs-course) `(Gumroad Free)`

### Deep-Dive Courses & Playbooks
- [The Complete Node.js Backend Developer Bootcamp (2026) + AI](https://www.udemy.com/course/express-typescript-nodejs-mongodb-more-the-real-path/) `(Udemy Paid)`
- [Build a Shop API: Advanced Node.js, TypeScript, and Stripe](https://www.udemy.com/course/build-a-shop-api-advanced-nodejs-typescript-and-stripe/) `(Udemy Paid)`
- [GraphQL with Apollo and Express: A Hands-On Approach](https://www.udemy.com/course/graphql-with-apollo-and-express-a-hands-on-approach/) `(Udemy Paid)`
- [Node.js & Backend Development Mastery](https://aymenkani.gumroad.com/l/nodejs-mastery-course) `(Gumroad Paid)`
- [Advanced Node.js & Modern Backend Systems Architecture](https://aymenkani.gumroad.com/l/zvcjra) `(Gumroad Paid)`
- [Node.js Performance Engineering Mastery — Optimize, Profile & Scale](https://aymenkani.gumroad.com/l/vsbjn) `(Gumroad Paid)`
- [Production-Grade Testing & Quality Engineering](https://aymenkani.gumroad.com/l/testing-engineering) `(Gumroad Paid)`
- [Before You Ship: The Production Readiness Checklist for Node.js APIs](https://aymenkani.gumroad.com/l/raixjs) `(Gumroad Paid)`
- [The Full-Stack Debugging Playbook — 6 Cheat Sheets](https://aymenkani.gumroad.com/l/6-cheat-sheets-full-stack) `(Gumroad Paid)`
- [Java, Spring Boot, & AI in 2026: The Modern Developer's Visual Guide](https://aymenkani.gumroad.com/l/java-spring-boot-AI-in-2026-the-modern-developer-s-visual-guide) `(Gumroad Paid)`

---

## Stage 3: Databases, Caching & Production Job Queues (PostgreSQL, Redis, BullMQ & Celery)

### Skills Checklist
- [ ] Design normalized relational schemas, composite/partial indexes, and read `EXPLAIN ANALYZE` plans in PostgreSQL
- [ ] Use ACID transactions, optimistic/pessimistic locking, and `Idempotency-Key` unique indexes to prevent double execution
- [ ] Implement Redis caching strategies (cache-aside, TTL jitter, Lua atomic rate limiting, avoiding thundering herds)
- [ ] Split HTTP APIs from background workers (`APP_MODE=api | worker`), persist audit rows *before* enqueueing, and route exhausted jobs to Dead-Letter Queues (DLQs)

### Open-Source Production Starters (MIT)
- [nestjs-bullmq-railway-starter](https://github.com/aymenkani/nestjs-bullmq-railway-starter) — Split NestJS 11 API/Worker, BullMQ, Bull Board, Drizzle/PostgreSQL, Redis, Idempotency-Key & DLQ `(MIT)`
- [fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) — FastAPI, Celery Worker (`acks_late=True`), Celery Beat, Flower, PostgreSQL & Redis `(MIT)`

### Deep-Dive Courses & Bundles
- [PostgreSQL Mastery — From Fundamentals to Production](https://aymenkani.gumroad.com/l/postgresql) `(Gumroad Paid)`
- [Databases for Modern Applications](https://aymenkani.gumroad.com/l/databases-for-modern-applications) `(Gumroad Paid)`
- [Redis & Caching Mastery — From Fundamentals to Production](https://aymenkani.gumroad.com/l/redis-and-caching-mastery-course) `(Gumroad Paid)`
- [Backend & Data Engineering Bundle (10 Hrs)](https://aymenkani.gumroad.com/l/backend-and-data-engineering) `(Gumroad Bundle)`

---

## Stage 4: System Design & Distributed Systems (Rate Limiting, Events, Microservices & Webhooks)

### Skills Checklist
- [ ] Choose and implement distributed rate-limiting algorithms (token bucket, sliding window log/counter via Redis Lua)
- [ ] Architect event-driven systems (transactional outbox, at-least-once delivery, idempotent consumers, backpressure)
- [ ] Build reliable outbound webhook engines (HMAC-SHA256 signing, DNS-resolving SSRF guards, exponential backoff, DLQ replay)
- [ ] Know when a modular monolith beats microservices — and how to design resilience (timeouts, circuit breakers, bulkheads)

### Open-Source Production Starters (MIT)
- [webhook-engine-railway-starter](https://github.com/aymenkani/webhook-engine-railway-starter) — Self-Hosted Webhook Delivery Engine with HMAC-SHA256, SSRF Guard, BullMQ Retries, DLQ & Dashboard `(MIT)`
- [telegram-bot-production-railway-starter](https://github.com/aymenkani/telegram-bot-production-railway-starter) — IPv4-Hardened `aiogram 3` Webhooks, FastAPI, Redis Worker, PostgreSQL `update_id` Deduplication & DLQ `(MIT)`

### Free Resources
- [Designing Rate Limiting Architecture: 2 Real-World Engineering Challenges](https://aymenkani.gumroad.com/l/rate-limiting-architecture-challenges) `(Gumroad Free)`
- [System Design Masterclass: Full-Stack Distributed Systems & Client-Server Architecture](https://aymenkani.gumroad.com/l/bkzswn) `(Gumroad Free)`

### Deep-Dive Courses & Bundles
- [System Design Mastery — Design Scalable, Reliable & Distributed Systems](https://aymenkani.gumroad.com/l/system-design-course) `(Gumroad Paid)`
- [Event-Driven Architecture Mastery](https://aymenkani.gumroad.com/l/event-driven-architecture-mastery) `(Gumroad Paid)`
- [Microservices Mastery — Build Scalable, Resilient & Secure Distributed Systems](https://aymenkani.gumroad.com/l/microservices-mastery-course) `(Gumroad Paid)`
- [System Design & Distributed Systems Bundle (9 Hrs)](https://aymenkani.gumroad.com/l/system-design-and-distributed-systems) `(Gumroad Bundle)`

---

## Stage 5: Cloud, DevOps & Self-Hosted Infrastructure (Linux, Docker, Kubernetes, Terraform, AWS & Azure)

### Skills Checklist
- [ ] Navigate Linux networking, systemd/PID 1 signal forwarding, process limits, and container diagnostics
- [ ] Build lean multi-stage Docker images (non-root user, `.dockerignore`, zero secrets baked into layers)
- [ ] Design CI/CD pipelines with automated tests, security scanning (SARIF), and zero-downtime rollouts
- [ ] Understand Kubernetes primitives (Deployments, Services, Probes, HPA, RBAC) and Terraform state traps
- [ ] Architect cloud workloads on AWS & Azure with least-privilege IAM and private networking

### Free Resources
- [The Strategic Blueprint of Microsoft Azure: Visual Sketch Deck](https://aymenkani.gumroad.com/l/the-strategic-blueprint-of-microsoft-azure) `(Gumroad Free)`
- [4 Azure Portfolio Projects Under $1](https://aymenkani.gumroad.com/l/bvjkdu) `(Gumroad Free)`

### Deep-Dive Courses & Playbooks
- [The 10-Day Linux for DevOps Learning Plan](https://aymenkani.gumroad.com/l/wfnjdw) `(Gumroad Paid)`
- [The Complete Docker Developer: Build, Ship, and Run](https://aymenkani.gumroad.com/l/docker) `(Gumroad Paid)`
- [DevOps & CI/CD Mastery — Build, Automate & Secure Modern Delivery Pipelines](https://aymenkani.gumroad.com/l/uspmzu) `(Gumroad Paid)`
- [Kubernetes Mastery — From Fundamentals to Production](https://aymenkani.gumroad.com/l/kubernetes-mastery-course) `(Gumroad Paid)`
- [Cloud & AWS: Learn Modern Cloud Architecture](https://aymenkani.gumroad.com/l/cloud-aws) `(Gumroad Paid)`
- [6 Counter-Intuitive Terraform Traps That Will Break Production](https://aymenkani.gumroad.com/l/6-terraform-traps-break-production) `(Gumroad Paid)`
- [Cloud, DevOps & Production Engineering Bundle (10 Hrs)](https://aymenkani.gumroad.com/l/cloud-devops-docker-kubernetes-security) `(Gumroad Bundle)`
- [Azure Visual Blueprints & Toolkits](https://aymenkani.gumroad.com/l/ugjbjk) — [AZ-900 Core Components](https://aymenkani.gumroad.com/l/yfsol) · [Shared Responsibility Deck](https://aymenkani.gumroad.com/l/vozfr) · [Azure from Scratch](https://aymenkani.gumroad.com/l/hhjrv) · [Node.js & NestJS on Azure](https://aymenkani.gumroad.com/l/uyfqma) · [Deploying NestJS & AI Agents to Azure](https://aymenkani.gumroad.com/l/kflqpe) `(Gumroad Paid)`

---

## Stage 6: AI Engineering, Machine Learning, RAG & MCP Servers

### Skills Checklist
- [ ] Understand ML fundamentals (regression, classification, evaluation metrics, overfitting, embeddings)
- [ ] Build production RAG pipelines (hybrid dense + BM25 search, chunking, reranking, citations, evaluation)
- [ ] Engineer production AI agents (structured outputs, tool schemas, retries, guardrails, observability, cost controls)
- [ ] Deploy hardened Remote MCP servers (Streamable HTTP, OAuth 2.1 + PKCE, RFC 8707 audience binding, rate limits, audit logs)

### Open-Source Production Starters (MIT)
- [mcp-oauth-railway-starter](https://github.com/aymenkani/mcp-oauth-railway-starter) — Hardened Remote MCP Server with OAuth 2.1/PKCE, DCR, RFC 8707 Audience Binding, Redis Lua Rate Limiting & PostgreSQL Audit Log `(MIT)`

### Free Resources
- [Machine Learning 101: Python, Data Science, Linear Regression](https://www.udemy.com/course/machine-learning-101-python-data-science-linear-regression/) `(Udemy Free)`
- [The Complete Machine Learning & Deep Learning with Keras — 30+ Guided Labs](https://aymenkani.gumroad.com/l/machine-learning-labs-python) `(Gumroad Free)`
- [Node.js Multimodal RAG Starter (PostgreSQL pgvector + BullMQ + R2)](https://aymenkani.gumroad.com/l/nodejs-enterprise-launchpad) `(Gumroad Free)`
- [RAG Architectures Foundation: From Naive Baselines to 2026 Enterprise Engineering](https://aymenkani.gumroad.com/l/lhshm) `(Gumroad Free)`
- [Graph Engineering Masterclass: Graph-Based Agent Memory & Orchestration](https://aymenkani.gumroad.com/l/seyyqp) `(Gumroad Free)`
- [Agentic Engineering vs. Software Engineering | Beyond Vibe Coding](https://aymenkani.gumroad.com/l/imjgb) `(Gumroad Free)`
- [AI Resource Toolkit](https://aymenkani.gumroad.com/l/wsybnu) `(Gumroad Free)`

### Deep-Dive Courses & Playbooks
- [Machine Learning with Python: Become a Practitioner](https://www.udemy.com/course/machine-learning-with-python-from-theory-to-practical-labs/) `(Udemy Paid)`
- [AI Engineering Mastery — Build Production-Ready AI Applications](https://aymenkani.gumroad.com/l/ai-engineering-mastery-course) `(Gumroad Paid)`
- [Production RAG Engineering: Managed Retrieval, Vector Databases & AI Knowledge Systems](https://aymenkani.gumroad.com/l/production-rag-engineering) `(Gumroad Paid)`
- [AI-Native Software Development — Build, Verify & Ship with Coding Agents](https://aymenkani.gumroad.com/l/ai-native-software-development-course) `(Gumroad Paid)`
- [How AI Agents Connect to AWS: MCP, IAM & Architecture](https://aymenkani.gumroad.com/l/qgkfu) `(Gumroad Paid)`
- [From Working Agent to Production Agent: Systems Engineering Handbook](https://aymenkani.gumroad.com/l/from-working-agent-to-production-agent) `(Gumroad Paid)`
- [Agentic Architecture in TypeScript (+ Technical Handbook)](https://aymenkani.gumroad.com/l/ycasch) · [TypeScript AI Agent Q&A Playbook](https://aymenkani.gumroad.com/l/aswph) `(Gumroad Paid)`
- [The Claude Code Enterprise Engineering Playbook](https://aymenkani.gumroad.com/l/gqroxf) · [Node.js Claude Agentic Systems Masterclass](https://aymenkani.gumroad.com/l/udjcj) `(Gumroad Paid)`
- [The AI Triage Agent Engineering Handbook](https://aymenkani.gumroad.com/l/the-ai-triage-agent-engineering-handbook) · [20 Production-Grade Meta-Prompts](https://aymenkani.gumroad.com/l/ungmdl) · [Mastering Software Development in the AI Era](https://aymenkani.gumroad.com/l/fqaxdu) `(Gumroad Paid)`
- [AI Engineering & AI-Native Development Bundle (5 Hrs)](https://aymenkani.gumroad.com/l/ai-engineering-ai-native-development) `(Gumroad Bundle)`

---

## Stage 7: AI-Era Application Security, Code Auditing & Agent Skills

### Skills Checklist
- [ ] Audit AI-generated PRs for characteristic LLM bugs (fallback secrets, `jwt.decode()`, `NEXT_PUBLIC_` leaks, raw SQL, `pull_request_target` RCE)
- [ ] Enforce server-side authorization (BOLA/IDOR, tenant isolation, PostgreSQL/Supabase RLS, SSRF protection)
- [ ] Integrate automated SAST/SARIF gates and structured security review playbooks into coding agents (Claude Code, Cursor, Codex, Antigravity)

### Open-Source CLI & Free Agent Skills (Apache-2.0)
- [ai-code-audit-lite](https://github.com/aymenkani/ai-code-audit-lite) — Zero-dependency pre-ship security CLI (`npx ai-code-audit-lite scan . --diff --fail-on high`) + **2 Free Agent Skills** (`npx skills add aymenkani/ai-code-audit-lite`) `(Apache-2.0)`

### Free Resources
- [(4 Hrs) AI-Era Code Auditing and Cybersecurity for Software Engineers](https://aymenkani.gumroad.com/l/ai-era-code-audit) `(Gumroad Free)`

### Deep-Dive Courses, Playbooks & Production Agent Skills
- [Code Auditing for Software Engineers: Security & Reliability](https://www.udemy.com/course/code-auditing-for-software-engineers-security-reliability/) `(Udemy Paid)`
- [Security Engineering Mastery — Build Secure Web, API, Cloud & AI Systems](https://aymenkani.gumroad.com/l/eeswxu) `(Gumroad Paid)`
- [The Enterprise DevSecOps Playbook: A 6-Part Visual Guide](https://aymenkani.gumroad.com/l/wqecdc) `(Gumroad Paid)`
- [Building a Secure AI PR Review Agent](https://aymenkani.gumroad.com/l/xsrsmz) `(Gumroad Paid)`
- [AI Code Auditing & Full-Stack Security: 13 Production Agent Skills (39 Playbooks)](https://aymenkani.gumroad.com/l/ai-security-auditing-agent-skills) `(Gumroad Paid)`
- [Autonomous Backend Architect: 14 Production Agent Skills for NestJS & Node.js](https://aymenkani.gumroad.com/l/agent-skills-nodejs-nestjs-enterprise) `(Gumroad Paid)`
- [The Autonomous Engineering & Security Suite (3-in-1: 28 Agent Skills + 4-Hr Auditing Course)](https://aymenkani.gumroad.com/l/autonomous-engineering-security-suite) `(Gumroad Bundle)`

---

## Stage 8: Engineering Judgment, System Interviews & AI-Era Career Strategy

### Skills Checklist
- [ ] Write crisp RFCs / technical design docs that surface failure modes, rollback plans, and trade-offs *before* coding
- [ ] Defend system design decisions under senior/staff interview follow-up questions
- [ ] Build proof-of-work portfolios (deployed systems, benchmarks, architecture write-ups) that stand out in the AI era

### Free Resources
- [What to Post on LinkedIn to Stand Out as a Developer](https://aymenkani.gumroad.com/l/wbjvw) `(Gumroad Free)`

### Deep-Dive Courses, Practice Exams & Playbooks
- [The AI-Native Software Architect: 6 Practice Exams (2026)](https://www.udemy.com/course/the-ai-native-software-architect-6-practice-exams/) `(Udemy Paid)`
- [104 Scenario-Based Strategic Thinking Challenges (Practice Exam)](https://aymenkani.gumroad.com/l/gkojgk) `(Gumroad Paid)`
- [The Engineering Judgment Playbook: Writing Tech Specs, Reviewing Code & Catching Hidden Bugs](https://aymenkani.gumroad.com/l/pfyvpe) `(Gumroad Paid)`
- [The Modern Software Engineer's Hiring & Interview Playbook (2026 Edition)](https://aymenkani.gumroad.com/l/modern-software-engineer-hiring-and-interview-playbook) `(Gumroad Paid)`
- [Stay, Evolve, or Exit: The 9-Deck Developer Field Guide for the AI Era](https://aymenkani.gumroad.com/l/stay-evolve-or-exit) `(Gumroad Paid)`
- [The Junior Anxiety: What If I Don't Know Enough?](https://aymenkani.gumroad.com/l/hwmnzj) `(Gumroad Paid)`
- [2026 Software Engineer Career & Interview Bundle (3-in-1)](https://aymenkani.gumroad.com/l/sjqqmo) `(Gumroad Bundle)`

---

## Production Open-Source Starters (1-Click Deploy)

Every starter below is MIT-licensed, zero-config, and runs with isolated production services (PostgreSQL 18, Redis 8, health probes, and hardened defaults):

| Starter | Stack | GitHub Source | 1-Click Cloud Deploy |
| :--- | :--- | :--- | :--- |
| **NestJS 11 + BullMQ Worker & Bull Board** | NestJS 11, BullMQ, Drizzle, Postgres 18, Redis 8 | [aymenkani/nestjs-bullmq-railway-starter](https://github.com/aymenkani/nestjs-bullmq-railway-starter) | [Deploy on Railway](https://railway.com/deploy/nestjs-11-bullmq-worker-bull-board-postg?referralCode=2psx_t) |
| **FastAPI + Celery Worker, Beat & Flower** | FastAPI, Celery 5, Beat, Flower, Postgres 18, Redis 8 | [aymenkani/fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) | [Deploy on Railway](https://railway.com/deploy/fastapi-celery-worker-beat-flower-postgr?referralCode=2psx_t) |
| **Hardened Remote MCP Server (OAuth 2.1)** | MCP SDK, Express 5, PKCE, DCR, RFC 8707, Postgres, Redis | [aymenkani/mcp-oauth-railway-starter](https://github.com/aymenkani/mcp-oauth-railway-starter) | [Deploy on Railway](https://railway.com/deploy/hardened-remote-mcp-server-oauth-21-post?referralCode=2psx_t) |
| **Self-Hosted Webhook Delivery Engine** | Node.js, HMAC-SHA256, SSRF Guard, BullMQ, DLQ, Dashboard | [aymenkani/webhook-engine-railway-starter](https://github.com/aymenkani/webhook-engine-railway-starter) | [Deploy on Railway](https://railway.com/deploy/self-hosted-webhook-delivery-engine-hmac?referralCode=2psx_t) |
| **Production Telegram Bot (IPv4-Hardened)** | `aiogram 3`, FastAPI Webhooks, Redis Worker, Postgres 18, DLQ | [aymenkani/telegram-bot-production-railway-starter](https://github.com/aymenkani/telegram-bot-production-railway-starter) | [Deploy on Railway](https://railway.com/deploy/production-telegram-bot-aiogram-3-redis-?referralCode=2psx_t) |
| **AI Code Audit Lite (CLI + 2 Agent Skills)** | Zero-dep Node.js 20+ SAST CLI + SARIF + `skills.sh` | [aymenkani/ai-code-audit-lite](https://github.com/aymenkani/ai-code-audit-lite) | `npx ai-code-audit-lite scan .` |

---

## Flagship All-in-One Bundles

If you prefer an all-in-one library rather than picking individual courses:

- **[Modern Developer Masterclass: Backend, Cloud & AI](https://www.udemy.com/course/modern-developer-masterclass-frontend-backend-cloud-ai-engineering/)** *(Udemy)* / **[30+ Hr Visual Edition](https://aymenkani.gumroad.com/l/the-modern-developer-masterclass-the-complete-software-engineering-cloud-devops-ai-course)** *(Gumroad)* — Full-stack System Design, PostgreSQL, Redis, Docker, Kubernetes, AWS, Security & AI Engineering.
- **[The Autonomous Engineering & Security Suite](https://aymenkani.gumroad.com/l/autonomous-engineering-security-suite)** *(Gumroad)* — 28 Production Agent Skills (NestJS/Node.js + AppSec Auditing) + 4-Hr Code Auditing Course.
- **[All My Products — Complete 59-Resource Library](https://aymenkani.gumroad.com/l/tqctey)** *(Gumroad)* — Lifetime access to every course, visual PDF guide, playbook, agent skill pack, and starter template in one bundle.

---

## Stay Connected & Contribute

- **Udemy Instructor Profile:** [udemy.com/user/aymen-559](https://www.udemy.com/user/aymen-559/)
- **Dev.to Engineering Articles:** [dev.to/ayka_code](https://dev.to/ayka_code)
- **Found a broken link or want a new topic/starter added?** Open an Issue or Pull Request!

If this roadmap helped you plan your next learning milestone, consider giving it a **Star** so other developers can find it.
