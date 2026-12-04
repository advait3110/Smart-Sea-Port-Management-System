# Smart Sea Port Management System: Port of Singapore

An AI-powered web application for managing and monitoring the daily operations of a sea port. It brings vessels, berths, cargo, gate trucks, incidents, equipment, documents and staff communication into one place, and adds machine-learning predictions as decision support.

This is an academic prototype (MCA final-year capstone). The case study is the **Port of Singapore**. It is not affiliated with the Maritime and Port Authority of Singapore (MPA) and does not use any confidential port data.

**Live demo:** https://smartport-singapore.duckdns.org(AWS should be ON)
**API docs (Swagger UI):** https://smartport-singapore.duckdns.org/api/docs

---

## Table of contents

1. [Key features](#key-features)
2. [How the modules fit together](#how-the-modules-fit-together)
3. [Tech stack](#tech-stack)
4. [Project structure](#project-structure)
5. [Roles and permissions](#roles-and-permissions)
6. [Machine-learning predictions](#machine-learning-predictions)
7. [Real-time updates](#real-time-updates)
8. [Data sources](#data-sources)
9. [Getting started (local setup)](#getting-started-local-setup)
10. [Configuration](#configuration)
11. [Testing](#testing)
12. [Deployment and DevOps](#deployment-and-devops)
13. [Security](#security)
14. [Known limitations](#known-limitations)
15. [Author](#author)

---

## Key features

| Module | What it does |
|---|---|
| **Dashboard** | Live overview: ships at berth and anchorage, available berths, trucks inside the port, open incidents, equipment needing attention, weather, throughput charts and recent activity. Every figure comes from the port's own records. |
| **Vessel Management** | List and details of vessels, with positions from AIS tracking. |
| **Live Port Map** | Leaflet map of the port with vessels, gates and real incidents. Authorised users can report an incident by right-clicking the map. |
| **Berth Management** | Ships at berth, at anchorage and underway, plus the available (vacant) berth numbers. |
| **Cargo Operations** | Cargo records and CSV imports of published port and cargo statistics. |
| **Gate & Truck** | Manual entry of truck entries and exits by the gate officer, with delete-one and clear-all options. |
| **Incident Management** | Report, assign, track and resolve incidents. Notifications go to the right roles for each incident type. |
| **Port Alerts** | Open incidents shown as alerts on a board, sorted by severity, with a critical banner. Updates instantly over WebSocket. |
| **Asset & Maintenance** | Register of equipment (cranes, forklifts, trucks and so on) with maintenance jobs, status and history. |
| **Port Communication** | Chat between accounts: one-to-one chats and role channels, documents, emoji, unread counters, right-click menus and pinned chats. |
| **Document Management** | Document library with versions, expiry reminders and visibility by role. Generates PDF reports of daily statistics with graphs. |
| **Audit Logs** | Read-only log of port activity, visible only to the Port Administrator and the Port Executive. |
| **Analytics** | Port statistics with date filters and eight charts, all drawn from real records. |
| **Delay Prediction** | Four tabs: Predict Vessel Delay, Berth Congestion, Cargo Throughput and Equipment Failure. |
| **User & Role Management** | Accounts, roles and per-role feature permissions. |
| **Profile and Security** | Profile picture, name, phone, password change and, for the administrator, accounts online and active sessions. |

There is no demo or placeholder data in the application. An empty register stays empty until someone enters the first record.

---

## How the modules fit together

```
Vessel → ETA → Berth Allocation → Berth Occupancy → Cargo Operation → Gate / Truck Activity → Departure
```

Weather and marine conditions influence these decisions. The machine-learning predictions support decisions and never act on their own.

---

## Tech stack

**Frontend:** React (JavaScript), Tailwind CSS, Leaflet, inline SVG charts

**Backend:** Python, FastAPI, Pydantic, SQLAlchemy, Alembic, JWT authentication, WebSockets

**Database:** PostgreSQL (Supabase)

**Machine learning:** Pandas, NumPy, Scikit-learn, XGBoost

**DevOps and cloud:** Docker, Docker Compose, Nginx, GitHub Actions, AWS (EC2, ECR, S3, Systems Manager, IAM, CloudWatch), Let's Encrypt, DuckDNS

**DevSecOps:** Semgrep, Gitleaks, Trivy, OWASP ZAP, Dependabot

**Testing:** Pytest, Postman, Swagger / OpenAPI

---

## Project structure

This is a monorepo with two main folders.

```
Smart-Sea-Port-Management-System/
├── smart-port-backend/
│   ├── app/
│   │   ├── api/            # dependencies and route files (auth, vessels, berths, incidents, ...)
│   │   ├── core/           # config, database, security
│   │   ├── models/         # SQLAlchemy models
│   │   ├── schemas/        # Pydantic schemas
│   │   ├── services/       # business logic (incidents, assets, audit, AIS collector, ...)
│   │   ├── ml/             # prediction models (vessel delay, berth congestion, cargo, equipment)
│   │   ├── scripts/        # seed and training scripts
│   │   └── main.py
│   ├── alembic/            # database migrations
│   ├── tests/              # pytest tests
│   ├── postman/            # Postman collection for all endpoints
│   ├── requirements.txt
│   └── .env.example
├── smart-port-frontend/
│   └── src/
│       ├── layouts/        # admin layout and authentication
│       ├── components/     # sidebar, navbar, cards and other shared parts
│       ├── views/          # one folder per page
│       ├── services/       # API client and live alerts connection
│       ├── routes.js
│       └── App.jsx
└── .github/
    ├── workflows/          # backend and frontend deploy, security scans, ZAP scan
    └── dependabot.yml
```

---

## Roles and permissions

Access is role-based (RBAC). Staff sign in with an **Admin ID** and password (the port has no e-mail addresses). There are eight fixed roles:

- Port Administrator (only one account)
- Port Operations Manager
- Vessel Management Officer
- Cargo Officer
- Gate & Truck Officer
- Security Officer
- Maintenance Officer
- Port Executive

The administrator can create further roles and choose which features each role can open. The backend checks permissions on every request. Hiding a menu item is never the only protection.

Audit Logs and PDF report generation are limited to the Port Administrator and the Port Executive, and the server enforces this.

---

## Machine-learning predictions

All predictions sit under **Intelligence & Analytics → Delay Prediction**.

1. **Predict Vessel Delay:** compares each ship's reported ETA with its actual arrival, trained on data the system collects itself. For ships about to arrive, the "Predict delay" button shows either the trained model's result or, until a model is trained, a clearly labelled estimate from live speed and distance.
2. **Predict Berth Congestion:** forecasts how many ships will be in port waters in 6, 12 and 24 hours, with a Low / Normal / High / Very high level based on the port's own history.
3. **Predict Cargo Throughput:** forecasts future cargo figures from the CSV files uploaded on Cargo Operations.
4. **Predict Equipment Failure:** a rule-based maintenance risk score, plus a machine-learning chance of breakdown in the next 30 days once enough breakdowns are recorded.

Rules followed by every model:

- A model is used only if it is at least **5% better** than simple guesses on a held-out test set. Otherwise the page says so and shows the simple estimate, labelled "not machine learning".
- No made-up figures. If there is not enough data, the page says what is missing.
- Trained models are saved in `ml_models/`.

---

## Real-time updates

- **WebSockets** (`/live/alerts`) update the Port Alerts page, the Live Port Map and the bell notifications instantly. The server only signals that something changed, and each page then reloads its own data through its normal permission-checked request.
- **Chat** and the remaining pages refresh by polling the REST API every few seconds.
- The WebSocket hub keeps connections in the memory of one backend process, which suits the single-server deployment. Several servers would need a broker such as Redis.

---

## Data sources

Only real, free and public data is used.

- **AISStream.io:** live ship positions and ETA reports, collected by a background service while the backend runs.
- **VesselAPI (free plan):** vessel details. The free quota is small.
- **MPA / SingStat statistics (data.gov.sg):** published container and cargo throughput, imported as CSV files.
- **Weather and marine conditions** for the port area.
- **Records entered by port staff** inside the application.

---

## Getting started (local setup)

### Requirements

- Python 3.11 or newer
- Node.js 18 or newer and npm
- A PostgreSQL database (a free Supabase project works)

### 1. Clone

```bash
git clone https://github.com/advait3110/Smart-Sea-Port-Management-System.git
cd Smart-Sea-Port-Management-System
```

### 2. Backend

```bash
cd smart-port-backend
python -m venv venv

# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own values (see [Configuration](#configuration)). Then create the first administrator account and start the server:

```bash
python -m app.scripts.seed_users
uvicorn app.main:app --reload
```

The API runs on http://127.0.0.1:8000 and the documentation is at http://127.0.0.1:8000/docs.

Most tables are created automatically on first use.

### 3. Frontend

```bash
cd smart-port-frontend
npm install
npm start
```

The app opens on http://localhost:3000. To point it at a different backend, set `REACT_APP_API_URL` (default `http://127.0.0.1:8000`).

### 4. Train the prediction models (optional)

Keep the backend running so the AIS collector gathers data. Once enough records exist, run the training scripts from `smart-port-backend`:

```bash
python -m app.scripts.train_vessel_delay
python -m app.scripts.train_berth_congestion
```

Without enough records the scripts print "NOT TRAINED", which is the correct result.

---

## Configuration

All secrets live in `smart-port-backend/.env`. **Never commit this file.** Use `.env.example` as the list of required settings. It includes:

- the PostgreSQL connection URL
- the JWT secret and token lifetime
- API keys for AISStream and VesselAPI

If a secret is ever exposed, rotate it immediately.

---

## Testing

```bash
cd smart-port-backend
pytest
```

- **Pytest** covers password hashing, JWT handling and schema validation. `pytest.ini` limits collection to `tests/`.
- **Postman:** import `smart-port-backend/postman/Smart-Port-API.postman_collection.json`. It covers every endpoint, and the login request saves its token automatically. Regenerate it with `scripts/gen_postman_collection.py` when routes change.
- **Swagger / OpenAPI:** available at `/docs` locally and `/api/docs` on the live site.

---

## Deployment and DevOps

**Hosting:** one AWS EC2 instance (t3.small, ap-south-1) with a permanent Elastic IP, running the backend and frontend in Docker containers behind Nginx. HTTPS uses Let's Encrypt with automatic renewal. The database stays on Supabase. Model files and AIS memory are kept on Docker volumes.

**CI/CD (GitHub Actions):** a push to `main` runs tests, builds a Docker image, scans it with Trivy, pushes it to a private ECR repository and deploys it to the EC2 instance through AWS Systems Manager, so no SSH key is used. Backend and frontend deploy separately, and a shared concurrency group stops two deployments from running at once. A dedicated least-privilege IAM user performs the deployment.

**DevSecOps:**

| Tool | Purpose | When it runs |
|---|---|---|
| Semgrep | Static code analysis | Every push and pull request |
| Gitleaks | Secret scanning | Every push and pull request |
| Trivy | Docker image vulnerabilities | Every image build |
| OWASP ZAP | Passive web scan of the live site | Weekly, and on demand |
| Dependabot | Dependency and base-image updates | Weekly |

**Nginx note:** WebSocket traffic needs the `Upgrade` and `Connection` proxy headers.

---

## Security

- JWT authentication with quiet renewal, and a clear on-screen message when a login ends.
- Role-based access checked by the server on every request.
- The login token is kept per browser tab and is never placed in a URL. The WebSocket sends it as its first message.
- Audit log rows cannot be changed or deleted, because a database trigger blocks it.
- Uploaded profile pictures are limited by type (checked by content) and size.
- Secret scanning and dependency scanning run automatically.

---

## Known limitations

- This is a prototype for study. It is not certified for real port operations.
- Berth numbers (B-01 to B-120) are generated from each ship's MMSI. The app does not hold a real berth database.
- Free data sources have limits. The VesselAPI free quota is small, and AIS history exists only from the moment the collector started running.
- Prediction models need enough real records before they can train. Until then the pages show labelled simple estimates or an explanation.
- Live alert connections are held in one process. Scaling to several servers would need a message broker.
- Some pages, for example Analytics and the PDF report, read the real `berths` table, so their berth figures can differ from the Dashboard.
- The PDF report uses a built-in font. Characters outside Western European letters print as "?".

---
## Screenshots
<img width="959" height="453" alt="Screenshot 2026-11-10 224841" src="https://github.com/user-attachments/assets/717c11d0-5e68-4002-9b95-84bd81cf67ac" />

<img width="1920" height="1080" alt="Screenshot (415)" src="https://github.com/user-attachments/assets/8260a7f2-983c-49f5-8882-0eea2713787c" />

<img width="1920" height="1080" alt="Screenshot (474)" src="https://github.com/user-attachments/assets/771cf67b-60b2-47f2-a833-b18f516d3ccf" />

## Author

**Advaith**: MCA final-year capstone project.
GitHub: [@advait3110](https://github.com/advait3110)
