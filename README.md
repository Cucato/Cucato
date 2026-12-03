# Hi, I'm Luan Cucato 👋

**Full Stack Developer (mid-level) · Python, Django, React and TypeScript · AI-assisted engineering**

I spent 4 years (Sep 2022 – Oct 2026) at **Zyriz**, a B2B SaaS that monitors prices on Brazilian marketplaces. I joined as an intern and grew into a mid-level full stack developer, with **~400 merged pull requests** across back-end, front-end and infrastructure.

🔭 **Open to remote roles:** Python/Django back-end, Full Stack (Django + React) or Software Engineer with an AI focus.

---

## 🚀 What I do

- **Back-end:** Python, Django and Django REST Framework, REST APIs with OpenAPI contracts, Celery + Redis queues, and PostgreSQL query optimization (`EXPLAIN ANALYZE`, N+1 removal) on tables with millions of rows
- **Front-end:** a React 19 + TypeScript SPA (Vite, Tailwind, shadcn/ui) talking to the API through a TypeScript client generated from the OpenAPI contract, plus server-driven UIs with Django + HTMX
- **Mobile:** React Native (Expo) with TypeScript
- **Quality:** TDD, pytest against a real PostgreSQL, Playwright E2E tests, CI on GitHub Actions and code review on every pull request
- **AI-assisted engineering:** Claude Code in a spec → issues → TDD → code review workflow, with project rules for the agents (`CLAUDE.md`, `AGENTS.md`). Every change still goes through tests and human review.

## 📈 By the numbers

| | |
|---|---|
| ~400 | pull requests merged at Zyriz |
| 7 → 52 | merged PRs per month after adopting AI-assisted engineering (Oct 2026) |
| 474 | automated tests on the BeriFiscal server |

---

## ⭐ Featured project

### [BeriFiscal](https://github.com/Cucato/berifiscal-app)

Collaborative price comparison built from Brazilian consumer receipts (NFC-e). The user scans the receipt's QR code, the server reads it from the state tax authority (SEFAZ-CE or SEFAZ-SP) in a Celery task, and every item becomes a real price to compare between stores. In closed beta in two cities.

- **Stack:** Django + DRF, PostgreSQL, Celery and Redis on Docker Compose, and a React Native (Expo) app in TypeScript
- **Engineering:** 474 tests in CI, business rules in a service layer, and every external integration behind its own interface
- **Privacy by design (LGPD):** personal data never reaches logs or Sentry, recorded consent, account deletion and an incident response plan

*The project's README is in Portuguese.*

## 🔨 Currently building

- **RAG with PostgreSQL + pgvector:** question answering over public Brazilian documents, with source citations and an evaluation set
- **Serverless on AWS Lambda:** a scheduled price monitor with EventBridge, e-mail alerts and CloudWatch

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-333?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-333?style=for-the-badge&logo=django)
![React](https://img.shields.io/badge/React-333?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-333?style=for-the-badge&logo=typescript)
![React Native](https://img.shields.io/badge/React_Native-333?style=for-the-badge&logo=expo)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-333?style=for-the-badge&logo=postgresql)
![Celery](https://img.shields.io/badge/Celery-333?style=for-the-badge&logo=celery)
![Redis](https://img.shields.io/badge/Redis-333?style=for-the-badge&logo=redis)
![Docker](https://img.shields.io/badge/Docker-333?style=for-the-badge&logo=docker)
![HTMX](https://img.shields.io/badge/HTMX-333?style=for-the-badge&logo=htmx)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-333?style=for-the-badge&logo=tailwindcss)
![pytest](https://img.shields.io/badge/pytest-333?style=for-the-badge&logo=pytest)
![Playwright](https://img.shields.io/badge/Playwright-333?style=for-the-badge&logo=playwright)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-333?style=for-the-badge&logo=githubactions)
![AWS](https://img.shields.io/badge/AWS_(S3,_SES)-333?style=for-the-badge&logo=amazonaws)
![Claude Code](https://img.shields.io/badge/Claude_Code-333?style=for-the-badge&logo=claude)

---

## 📫 Contact

- LinkedIn: [luan-cucato-fachinetti](https://www.linkedin.com/in/luan-cucato-fachinetti-51309097/)
- Email: luancucato@gmail.com
