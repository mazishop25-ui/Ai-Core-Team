# MaziShop AI Co-Team

A staged foundation for a virtual AI company team for MaziShop.

## What is included now
- Existing browser dashboard prototype (`index.html`, `styles.css`, `app.js`).
- Backend API for employee profiles, tasks, company memory, activity messages and CEO approval records.
- AI task worker using an OpenAI API key stored only on the server.
- PostgreSQL + Redis Docker Compose setup and seed roles for COO, CTO, CMO, CFO, retail sales, investor relations and HR.

## What is not live yet
The browser dashboard is not yet wired to the backend. Web research, Gmail/LinkedIn/calendar connectors, voice meeting rooms, recurring schedules, multi-agent delegation and real external-action execution still need implementation and account authorization. Approval records do not execute external actions.

## Start backend
See `server/README.md`. Keep `.env` private and never upload it to GitHub.

## Deployment shape
- Frontend: GitHub Pages or a static hosting provider.
- API + worker: DigitalOcean or another backend host.
- Database: PostgreSQL.
- Queue: Redis.
- AI: server-side model API key.

This is a development foundation, not a production-secure autonomous service yet. Complete authentication, security review, backups and integration testing before using company-sensitive data.
