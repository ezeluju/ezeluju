# Hi, I'm Ezequiel

**Backend .NET Developer · Testing · Co-Founder at [Nodo](https://nodoonline.com)**

5th-year Information Systems Engineering student at Universidad Adventista del Plata and co-founder of [Nodo](https://nodoonline.com), where we build and run SaaS products in production for real clients.

My focus is backend development with **C# and .NET**: APIs with ASP.NET Core and Entity Framework Core on PostgreSQL, and integration tests against real databases with Docker and Testcontainers instead of mocks. At Nodo I also work with Next.js and TypeScript, application security, infrastructure and CI/CD.

---

## What I work on at Nodo

Most of my work lives in Nodo's private repositories, so here's a summary.

- **[Hospeda](https://hospeda.nodoonline.com)**, a multi-tenant hospitality SaaS (C#/.NET + Next.js): payments and refunds, public checkout, external calendar sync, and the admin panel and booking websites.
- **Security:** implemented the fixes from a security audit of Hospeda (authentication, sessions and input validation) and upgraded vulnerable dependencies.
- **Quality:** unit, integration and E2E test suites (xUnit, Testcontainers, Playwright) and CI with GitHub Actions on self-hosted runners.
- **Nodo gestión:** internal dashboard for clients, projects and team time, built with Next.js 15, React 19, PostgreSQL and Drizzle.
- **Chatbot service:** designed the architecture and built the foundation of a .NET 10 service for WhatsApp, Instagram and Messenger, with per-client data isolation.

---

## The reservation platform behind Hospeda

Hospeda grew out of a [reservation platform](https://github.com/urielpaul/reservation-platform) our team built for a real cabin complex. I wrote most of its automated test suite, module by module: unit and integration tests against real PostgreSQL with Testcontainers, covering reservations (pricing, availability, real-time holds over SignalR, the state machine and payments), external calendar sync, authentication and tokens, push notifications, the audit log, statistics and clients.

I measured branch coverage instead of line coverage, and the suite caught real bugs that had gone unnoticed, such as client deactivation never working and a database cascade that deleted a guest's reservations along with the guest.

---

## Stack

- **Backend:** C# · .NET 8/10 · ASP.NET Core · Entity Framework Core · PostgreSQL · REST APIs
- **Testing:** xUnit · Testcontainers · Moq · Playwright · Vitest
- **Frontend:** TypeScript · Next.js · React
- **Infra:** Docker · GitHub Actions · Keycloak

---

[LinkedIn](https://www.linkedin.com/in/ezequiel-zunino) · [Nodo](https://nodoonline.com) · [Hospeda](https://hospeda.nodoonline.com)
