# MaziShop AI Co-Team

MaziShop AI Co-Team is currently a static, browser-based dashboard prototype. It has no application backend or package-manager dependencies; dashboard data is sample data held in browser memory and is reset on reload.

## Run the dashboard

Serve the repository root with any static file server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Optional local data services

Docker Compose starts PostgreSQL and Redis for future backend development; neither service is connected to the dashboard yet.

1. Copy `.env.example` to `.env` and set `POSTGRES_PASSWORD` to a strong local password.
2. Start the services with `docker compose up -d`.
3. Check their status with `docker compose ps`.

The database and Redis ports bind to localhost only. Compose requires an explicit password instead of silently using a weak default. The named volumes retain data when the containers stop.

## Current scope and production readiness

This repository does not currently contain a `package.json`, backend/API, Prisma schema or migrations, Dockerfile, or automated test suite. Consequently there are no Prisma validation, application build, or backend tests to run; the Compose services are infrastructure only. The dashboard's AI, approvals, meetings, tasks, and employee changes are demonstrations and do not persist or perform external actions.

Before production use, implement and test the backend and data model, authentication and authorization, secure secret management, database migrations and backups, and monitoring. The current prototype and local Compose setup are not a production deployment.
