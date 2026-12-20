<div align="center">

# 🎟️ MakeQ
### Smart Event & Hackathon Queue + Digital Token Management System

**Eliminate physical lines at hackathons and competitions with tracked digital tokens for food orders, dietary queues, merchandise drops, and prize distribution.**

<p>
  <a href="https://arjun-singhal08.onrender.com">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80_Live_Demo-0D1117?style=for-the-badge&labelColor=1F6FEB&color=58A6FF" alt="Live Demo" />
  </a>
  <a href="https://github.com/arjun-singhal08/makeq/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge&logo=open-source-initiative&logoColor=white" alt="MIT License" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/Flask-3.0%2B-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLAlchemy-3.1%2B-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=0D1117" alt="Render" />
</p>

> 🌐 **Live Production Showcase:** **[https://arjun-singhal08.onrender.com](https://arjun-singhal08.onrender.com)**  
> 🔑 **Demo Organizer Control Deck (`/admin`):** Username `admin` · Password `hackathon2026`

</div>

---

## 💡 What This Project Does (In Plain English)

> At 500+ person hackathons and competitions, food pickups, dietary meals, swag/merchandise drops, and prize collections usually turn into chaotic 45-minute physical lines where items run out or get double-claimed.
>
> **MakeQ** replaces physical lines with **cryptographically tracked digital tokens (`MQ-XXXXXX`)** and staggered 15-minute pickup windows. Participants book from their phone, watch live **Now Serving** boards on venue screens, and redeem their token fairly—while organizers manage **food orders, dietary queues, merchandise drops, and prize distribution** from one real-time control deck with live depletion alerts and one-click leftovers broadcasts.

---

## 🗺️ System Architecture & Token Flow

```mermaid
flowchart LR
    P["📱 Participant Phone<br/>Book Slot & Claim Digital Token"] --> API["⚡ Flask Backend<br/>Row-Locked Atomic Inventory<br/>SHA-256 Claim Verification"]
    O["🎛️ Organizer Deck (/admin)<br/>Call Next • Pause • Broadcast"] --> API
    API --> DB[("🗄️ PostgreSQL / SQLite<br/>Events • Queues • Slots • Tokens")]
    API -->|"4s Live Polling<br/>/api/display"| TV["📺 Venue Stage Display (/display)<br/>NOW SERVING • NEXT IN LINE"]
```

---

## ✨ Flagship Capabilities

| Area | What MakeQ Handles |
| :--- | :--- |
| **🎟️ Digital Token Management** | Issues unique public ticket IDs (`MQ-XXXXXX`) paired with 32-byte cryptographic claim codes (stored as SHA-256 digests) to prevent double-claims across **food, dietary meals, merch drops, and prizes**. |
| **🍱 Segregated Station Queues** | Independent real-time queues for **Standard, Halal, Vegetarian, Vegan, and Gluten-Free** stations (plus configurable distribution stations for swag & prizes). |
| **⏱️ Staggered 15-Min Windows** | Capacity-capped pickup slots smooth venue foot traffic and use database row-level locking (`SELECT ... FOR UPDATE`) to block overbooking under heavy concurrency. |
| **📺 Venue Stage Display (`/display`)** | High-contrast dark-slate projector board (`#0F172A`) polling `/api/display` every 4 seconds with **NOW SERVING**, **NEXT IN LINE**, and live announcement tickers. |
| **⚡ Organizer Control Deck (`/admin`)** | Full ticket state machine (`WAITING → CALLED → IN_SERVICE → COMPLETED / NO_SHOW / REQUEUE`), live depletion bars (🟢 >35%, 🟡 15–35%, 🔴 <15%), station Pause/Resume, and 1-click **Second-Round Leftovers Broadcast**. |
| **👥 Team Meal Coordination** | Allows entire hackathon teams to submit coordinated meal preferences in a single flow. |

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, Flask 3.0+, Gunicorn (2 workers, 4 threads) |
| **Data & ORM** | SQLAlchemy 3.1+, Alembic / Flask-Migrate, PostgreSQL (`psycopg3`) & local SQLite |
| **Frontend & Live Layer** | Semantic HTML5, CSS Variables, Inter & JetBrains Mono, 4-second CORS REST polling |
| **Testing & Hosting** | `pytest` (46 unit & integration tests, 100% pass rate), Render (`render.yaml`, `Procfile`) |

---

## ⚡ Quickstart (Local Development)

```bash
# 1. Clone and enter repo
git clone https://github.com/arjun-singhal08/makeq.git
cd makeq

# 2. Create and activate virtual environment
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies & run
pip install -r requirements.txt
python app.py
```

On first launch, MakeQ auto-initializes `instance/makeq.db` with a seeded *"Hackathon 2026 Logistics"* event (Breakfast, Lunch, Dinner + 5 dietary queues + 15-minute pickup slots).

- **Participant Portal:** `http://127.0.0.1:5000/`
- **Venue Stage Display:** `http://127.0.0.1:5000/display`
- **Organizer Control Deck:** `http://127.0.0.1:5000/admin` *(Default demo login: `admin` / `hackathon2026`)*

```bash
# Run the test suite (46 tests)
pytest
```

---

## 📡 Public REST API & Environment Variables

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/queues` | Live JSON snapshot of all stations, waiting counts, `now_serving`, `next_up`, and announcements |
| `GET /api/display` | Optimized payload for high-resolution venue projectors and stage displays |

| Environment Variable | Description |
| :--- | :--- |
| `DATABASE_URL` / `MAKEQ_DATABASE_URL` | PostgreSQL URI (auto-adapted for `postgresql+psycopg://`) |
| `MAKEQ_SECRET_KEY` | Flask session secret key |
| `MAKEQ_ADMIN_USERNAME` / `MAKEQ_ADMIN_PASSWORD` | Organizer control deck credentials |
| `MAKEQ_ENV` / `PORT` | Runtime environment (`production`) and Gunicorn port |

---

<div align="center">
  <sub>Built by <a href="https://github.com/arjun-singhal08">Arjun Singhal</a> · Business AI Systems @ NUS · Licensed under <a href="LICENSE">MIT</a></sub>
</div>
