<h1 align="center">Mauricio Salinas</h1>

<p align="center">
  <b>Backend Developer · Python · FastAPI · Django/DRF · NestJS · Event-driven · Applied AI</b>
</p>

<p align="center">
  <a href="https://mauridev94.github.io"><img src="https://img.shields.io/badge/Portfolio-2b6cb0?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/mauricio-salinas-rubio"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:maundrex@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/English-Advanced-2b6cb0?style=flat-square" alt="Advanced English">
</p>

---

### 👨‍💻 About me

Backend developer focused on **Python**, **REST API design**, and **distributed systems**. I build services applying **Clean Architecture, DDD, and TDD**, tested against real PostgreSQL in CI — from auth-heavy modular monoliths to **event-driven microservices** with RabbitMQ (idempotency, dead-letter queues, eventual consistency, end-to-end observability), including an **AI assistant service in NestJS**: an LLM agent with read-only tools whose citations are built by the server, not the model.

I also measure AI features instead of trusting them: the assistant has an **eval set** of 19 questions, 9 of them adversarial, run against the real model.

I care about the **why** behind every decision, not just code that works.

### 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,django,nestjs,postgres,redis,rabbitmq,docker,githubactions,ts,react,nextjs,git,linux&theme=light" alt="stack">
</p>

**Languages:** Python · SQL · TypeScript  
**Backend:** FastAPI · Django / DRF · Pydantic v2 · SQLAlchemy 2.0 · Alembic · NestJS · Prisma  
**Messaging & Events:** RabbitMQ (aio-pika) · idempotency · DLQ · retries  
**Data:** PostgreSQL · Redis · Supabase  
**Testing:** pytest · TDD · testcontainers · branch coverage · Vitest  
**Frontend:** React · Next.js · TanStack Query · Tailwind CSS  
**DevOps & Obs:** Docker · GitHub Actions · structlog (JSON logging) · correlation IDs  
**Applied AI:** LLM agents with tool calling (Gemini API) · grounded answers with citations  
**AI tooling:** Claude Code (skills, subagents, hooks) · OpenCode  

### 🚀 Featured Projects

| Project | What it is | Highlights |
|---|---|---|
| **[event-driven-orders](https://github.com/MauriDev94/event-driven-orders)** | E-commerce order system, 4 microservices over RabbitMQ (3 in Python, 1 in NestJS) | LLM agent (Gemini) with read-only tools and server-verified citations · CQRS read model · Redis rate limit · idempotency · atomic stock reservation · DLQ + backoff · 367 tests · 24 ADRs |
| **[MedBook](https://github.com/MauriDev94/MedBook)** | Medical appointment booking API (Django + DRF) | State machine · object-level RBAC · race-safe booking · TDD (715 tests, 99.6% branch) · CI against real PostgreSQL |
| **[Api_monolith](https://github.com/MauriDev94/Api_monolith)** | Modular monolith with Clean Architecture (FastAPI) | JWT rotation + reuse detection · Google SSO · OTP · SQLAlchemy + Alembic · 263 tests · deployed on Render |
| **[monolith-frontend](https://github.com/MauriDev94/monolith-frontend)** | React + TypeScript SPA for Api_monolith | HttpOnly-cookie session · OpenAPI-generated types · TanStack Query · 155 tests · deployed on Vercel |

### 🤝 Connect

<a href="https://mauridev94.github.io">Portfolio</a> · <a href="https://linkedin.com/in/mauricio-salinas-rubio">LinkedIn</a> · <a href="mailto:maundrex@gmail.com">maundrex@gmail.com</a>

<sub>Open to backend (Python or Node), full-stack and applied-AI roles · Remote or Santiago, Chile</sub>
