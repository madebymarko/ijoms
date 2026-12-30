# Job Pilot (iJOMS)

[![CI](https://github.com/madebymarko/ijoms/actions/workflows/ci.yml/badge.svg)](https://github.com/madebymarko/ijoms/actions/workflows/ci.yml)

A web platform for field-service teams: log a job, assign a technician, track it against its deadline,
and report on the results. Each company's data is separate, and what people can do depends on their role.

**[Live demo](https://ijoms.vercel.app)** · sign in as `opsmanager@ijoms.com` with `Test@1234`
([other roles](#demo-accounts))

"iJOMS" (Intelligent Job & Operations Management System) is the original name, kept in the repository and URLs.

![Dashboard with job counts, status chart and recent jobs](docs/screenshots/dashboard.png)

## What it does

- **Job lifecycle:** open, assigned, in progress, escalated and closed. The API refuses any move the state machine does not allow.
- **SLA deadlines:** overdue jobs escalate automatically and notify the assignee, the creator and managers.
- **Five roles:** Admin, Operations Manager, Supervisor, Technician and Finance Officer, enforced in the API.
- **Several companies:** every query is limited to the signed-in user's company.
- **Reporting:** job volume, SLA compliance, technician performance, escalation trends, CSV export.
- **Audit log:** a searchable record of who changed what.
- **Notifications:** in-app, email, and WhatsApp when credentials are configured.

| Jobs | Analytics |
|---|---|
| ![Job list with priority, status and SLA columns](docs/screenshots/jobs.png) | ![Analytics charts](docs/screenshots/analytics.png) |

## How it works

```mermaid
flowchart LR
  B[Browser<br/>Next.js on Vercel] -->|JWT over HTTPS| A[Django REST API<br/>on Vercel]
  A --> D[(PostgreSQL)]
  C[GitHub Actions schedule] -->|X-Cron-Secret| A
  A --> E[Email]
  A --> W[WhatsApp Cloud API]
```

| Layer | Technology |
|---|---|
| Backend | Python, Django, Django REST Framework, SimpleJWT |
| Frontend | TypeScript, Next.js App Router, Tailwind CSS, shadcn/ui, Recharts |
| Database | PostgreSQL, or SQLite for local work |

```
backend/
  accounts/        users, companies, sign-in, role permissions
  jobs/            jobs, status state machine, SLA escalation
  analytics/       reports and CSV export
  notifications/   in-app, email and WhatsApp
  noticeboard/     announcements by role
  auditlog/        audit trail
frontend/src/
  app/             pages: (auth) and (dashboard)
  components/      shared UI
  lib/             API client and session handling
```

## Run it locally

You need Python 3.12 and Node.js 24.

```bash
git clone https://github.com/madebymarko/ijoms.git
cd ijoms/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # sets DEBUG=True for local work
python manage.py migrate
python manage.py seed_data        # 60 jobs, 10 users, notices and audit entries
python manage.py runserver        # http://localhost:8000
```

In a second terminal:

```bash
cd ijoms/frontend
npm ci
cp .env.example .env.local
npm run dev                       # http://localhost:3000
```

### Configuration

Every backend setting is listed with a comment in [`backend/.env.example`](backend/.env.example). The ones
that matter most:

| Variable | Purpose |
|---|---|
| `DEBUG` | Off by default. `True` for local work only |
| `DJANGO_SECRET_KEY` | Required when `DEBUG` is off; the server will not start without it |
| `DATABASE_URL` | PostgreSQL connection string. Blank uses SQLite |
| `CRON_SECRET` | Protects the SLA endpoint, which refuses every call while this is blank |
| `WHATSAPP_*` | Turn on WhatsApp. Messages outside Meta's 24-hour window need an approved template |

### SLA checks

```bash
python manage.py check_sla              # once
python manage.py check_sla --loop 300   # every 5 minutes, for development
```

In production, [a scheduled workflow](.github/workflows/sla-cron.yml) calls `POST /api/jobs/run-sla-check/`
with the `X-Cron-Secret` header. GitHub pauses scheduled workflows in repositories with no recent activity,
so a real deployment should use a dedicated scheduler.

## Demo accounts

Invented people; every password is `Test@1234`. They exist only after `seed_data`, and on the live demo.

| Email | Role |
|---|---|
| `director@ijoms.com` | Admin |
| `opsmanager@ijoms.com` | Operations Manager |
| `supervisor1@ijoms.com`, `supervisor2@ijoms.com` | Supervisor |
| `tech1@ijoms.com` to `tech5@ijoms.com` | Technician |
| `finance@ijoms.com` | Finance Officer |

| | Admin | Ops Manager | Supervisor | Technician | Finance |
|---|:---:|:---:|:---:|:---:|:---:|
| View jobs | All | All | All | Own | Read-only |
| Create, edit, assign jobs | No | Yes | Yes | No | No |
| Update status | Yes | Yes | Yes | Own | No |
| Reopen closed jobs | Yes | Yes | Yes | No | No |
| Analytics | Yes | Yes | Limited | No | No |
| Create notices | Yes | Yes | Yes | No | No |
| Audit log | Yes | Yes | No | No | No |
| Manage users | Yes | No | No | No | No |

<details>
<summary>API endpoints</summary>

| Endpoint | Purpose |
|---|---|
| `POST /api/auth/login/` | Get JWT tokens |
| `POST /api/auth/register/` | Self-registration, always as a Technician |
| `GET, PATCH /api/auth/me/` | Own profile |
| `POST /api/auth/change-password/` | Change own password |
| `GET, POST /api/auth/users/` | List and create users (Admin) |
| `PATCH /api/auth/users/<id>/` | Update a user (Admin) |
| `POST /api/auth/users/<id>/set-password/` | Reset a password (Admin) |
| `GET /api/jobs/`, `POST /api/jobs/create/` | List and create jobs |
| `GET, PATCH /api/jobs/<id>/` | Job detail and edits |
| `POST /api/jobs/<id>/status/` | Change status |
| `POST /api/jobs/<id>/assign/` | Assign a technician |
| `POST /api/jobs/run-sla-check/` | Escalate overdue jobs (`X-Cron-Secret`) |
| `GET /api/notifications/`, `GET /api/noticeboard/` | Notifications and notices |
| `GET /api/analytics/summary/` | Also `technician-performance/`, `job-volume/`, `escalation-trends/`, `export/jobs/` |
| `GET /api/audit-logs/` | Audit entries |

</details>

## Tests

```bash
cd backend && ruff check . && python manage.py test
cd frontend && npm run lint && npm run typecheck && npm run build
```

The backend suite covers sign-up, permissions, company separation, the job state machine and SLA escalation.
The frontend has no automated tests yet.

## Limits

- The frontend keeps JWTs in `localStorage`, so a cross-site scripting bug could expose them. HTTP-only cookies would be safer.
- Notifications are sent during the request. A queue would suit higher volumes.

## Contributing and licence

Please open an issue and wait for a reply before starting work: see [CONTRIBUTING.md](CONTRIBUTING.md).
The code is source-available under [PolyForm Noncommercial 1.0.0](LICENSE.md). Commercial use needs my
written agreement.
