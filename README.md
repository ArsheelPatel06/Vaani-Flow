# VaaniFlow AI

**Your business. Your language. Your voice.**

VaaniFlow AI is a voice-first operations assistant concept for neighborhood retailers. This hackathon MVP demonstrates how a kirana shop can prepare and confirm orders, check inventory, manage customer credit balances, and record payments through a simple dashboard.

> **Prototype scope:** The included voice feature uses browser speech recognition where supported (typically Chrome/Edge). It is not a Gemini Live API connection. Payment entries are bookkeeping records only; this demo does not connect to UPI, banks, or payment gateways. The app uses sample data and is not production-ready.

## What works in this MVP

- Responsive dashboard with store metrics and inventory overview.
- Customer and product selection backed by SQLite.
- Order draft and explicit confirmation workflow.
- Stock validation before confirmation and stock deduction after confirmation.
- Customer credit-limit validation for credit orders.
- Duplicate-request protection using an idempotency key.
- Payment recording that reduces the selected customer's outstanding balance.
- Browser voice-to-text input in Telugu, Hindi, or English (browser support and recognition quality vary). Recognised details are placed into the order form for the shopkeeper to review.
- FastAPI API documentation at `/docs`.

## Architecture

```text
Browser dashboard (HTML / CSS / JavaScript)
              |
              | HTTP / JSON
              v
       FastAPI application
              |
       Business service layer
              |
          SQLite DB
```

The frontend is served by FastAPI, so the app runs on a single port. No separate frontend development server is required for this MVP.

## Run locally

Requirements: Python 3.11 or newer.

### Windows PowerShell

```powershell
cd vaaniflow_ai_source\backend
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn vaaniflow.main:app --host 0.0.0.0 --port 8000 --reload
```

### Linux / macOS / GitHub Codespaces

```bash
cd vaaniflow_ai_source/backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn vaaniflow.main:app --host 0.0.0.0 --port 8000 --reload
```

Open `http://127.0.0.1:8000`. In GitHub Codespaces, open the **Ports** tab, make port `8000` available, and open its forwarded URL. Codespaces forwarding is a development/demo URL, not permanent hosting.

## Run with Docker

From the project root (the folder containing `Dockerfile` and `docker-compose.yml`):

```bash
docker compose up --build
```

Open `http://localhost:8000`. Stop with `Ctrl+C`; use `docker compose down` to stop and remove the container. The named Docker volume keeps the SQLite database between container restarts.

## Demo walkthrough

1. Open the dashboard and review the sample products and customers.
2. Select Telugu, Hindi, or English and press **Start speaking** (Chrome/Edge recommended). Try: `Ramesh, 2 rice bags`.
3. Check the recognised customer, product, and quantity. Correct anything that was not recognised.
4. Press **Review order**. The backend checks stock and, for credit orders, available credit.
5. Press **Confirm and save order**. Only then is stock reduced and (for credit orders) customer outstanding increased.
6. Record a sample payment in the Customer Accounts section and observe the outstanding balance update.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/products` | List products and stock |
| GET | `/api/customers` | List customer balances |
| GET | `/api/orders` | List recent orders |
| POST | `/api/orders/draft` | Validate and create a pending order |
| POST | `/api/orders/{order_id}/confirm` | Confirm an order and update stock/credit |
| POST | `/api/payments` | Record a payment and reduce outstanding |

Interactive API docs: `http://127.0.0.1:8000/docs`.

## Gemini integration path

The current runnable MVP does not call Gemini. For a hackathon extension, connect a server-side Gemini model to convert multilingual speech/text into a structured order intent, then keep the same confirmation and business-validation flow. Keep API keys on the server in environment variables; never commit secrets. See `docs/GEMINI_LIVE_INTEGRATION.md` for the integration boundary and safe implementation checklist.

## Project layout

```text
vaaniflow_ai_source/
├── backend/
│   ├── vaaniflow/
│   │   ├── agent/       # optional integration scaffold
│   │   ├── db.py        # SQLite schema and sample data
│   │   ├── main.py      # FastAPI routes and static hosting
│   │   ├── schemas.py   # request validation
│   │   └── services.py  # order, stock, credit and payment logic
│   └── requirements.txt
├── frontend/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── docs/
├── Dockerfile
└── docker-compose.yml
```

## Production-readiness gaps

Before using this with real shops: add authentication and role-based access, tenant isolation, audit logs, HTTPS, backups, database migrations, rate limiting, monitoring, stronger input validation, and real payment-provider verification. Replace SQLite with a managed database for multi-user deployment. Review privacy, consent, and retention for voice data.
