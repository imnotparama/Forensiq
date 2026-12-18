# Forensiq - Crime Intelligence System

Forensiq is a crime-intelligence dashboard. A FastAPI backend serves suspect, crime, and live-feed data from a local SQLite database, and a React (Vite) frontend displays it.

## Features

- Dashboard with crime activity overview and stats cards
- Suspect directory and suspect detail pages
- Suspect network view
- Live feed of intel events
- AI-assisted intelligence endpoints

## Project structure

- `backend/` - FastAPI app (`main.py`), SQLite database (`crime_intel.db`), AI engine, and data scripts
- `frontend/` - React + Vite + Tailwind UI
- `api/index.py` - serverless entry point for Vercel
- `requirements.txt` - Python dependencies

## Run locally

Backend:

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```
