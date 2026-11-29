# CareScout

**An autonomous AI employee that finds family doctors accepting new patients in London, Ontario.**

> ## ⚠️ Project Status Notice
> **The live application is currently offline.** CareScout depends on paid third-party APIs, namely **TinyFish** (live browser automation) and **Google Gemini** (policy parsing and ranking). The API credits that funded the hackathon build have been exhausted, so scans will fail until credits are replenished. The code in this repository is complete as submitted, and the full working system is shown in the demo video below.

## 🎥 Demo

[![CareScout Demo](https://img.youtube.com/vi/SWPaTlo7GfA/maxresdefault.jpg)](https://www.youtube.com/watch?v=SWPaTlo7GfA)

**Watch the demo:** https://www.youtube.com/watch?v=SWPaTlo7GfA

## The Problem

Over two million Ontarians do not have a family doctor. Finding one means manually visiting dozens of clinic websites, reading unclear policies, and filling out the same waitlist forms again and again, only to find out the clinic is full.

## What CareScout Does

1. **Hunts** across real, public clinic websites in London, ON to find which ones are accepting new patients.
2. **Extracts evidence** by quoting the exact line on the clinic's site that supports each status (Accepting, Waitlist Open, or Not Accepting).
3. **Ranks** clinics against the patient's preferences using Gemini.
4. **Auto-fills** public waitlist and intake forms with the patient's details.
5. **Stops before Submit.** CareScout never clicks the final Submit button. A human reviews and approves every application.

## Architecture

| Layer | Stack | Responsibility |
|---|---|---|
| `backend/` | Python, FastAPI, Uvicorn | API, orchestration |
| Web agents | TinyFish Python SDK | Live browsing, form-filling, monitoring |
| Reasoning | Google Gemini API | Parsing and ranking clinic policies |
| `frontend/` | React dashboard | Patient profile, live agent feed, clinic status cards, auto-fill preview |

### API

| Endpoint | Purpose |
|---|---|
| `GET /health` | Health check |
| `POST /api/scan` | Scan clinic sites and return status plus evidence for each |
| `POST /api/rank` | Rank clinics against patient preferences |
| `POST /api/apply` | Fill a waitlist form and stop for human review |

## Getting Started

> Requires active TinyFish and Gemini API keys.

```bash
git clone https://github.com/abdul-cl/hackwestern26.git
cd hackwestern26
```

Create a `.env` file in the repository root (see `backend/.env.example`):

```
TINYFISH_API_KEY=your_tinyfish_key
GEMINI_API_KEY=your_gemini_key
```

Run the backend:

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Run the frontend:

```bash
cd frontend
npm install
npm run dev
```

## Safety and Privacy

- **Human in the loop:** form submission is always left to the user.
- **Public data only:** CareScout only visits publicly accessible clinic pages.
- **No secrets in the repo:** API keys live in `.env`, which is git-ignored.

## Built At

Hack Western 26, for the TinyFish, Sun Life (Best Health Hack), Gemini, and Entire tracks.

## Team

- **Abdul**: backend, agents, and API
- **Ayush**: frontend and UX
