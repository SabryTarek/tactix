# Tactos

AI-powered football match analysis platform — tactical board editor, video analysis, event tagging, and an AI football analyst. Inspired by LongoMatch and Metrica Sports.

This is a monorepo containing both the web client and the API server:

| Folder | App | Stack |
|---|---|---|
| [`frontend/`](frontend/) | Web client | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Zustand |
| [`backend/`](backend/) | REST API | Node.js, Express 5 (ESM), MongoDB + Mongoose, JWT auth |

## Features

- **Match Dashboard** — CRUD for football matches with team logos, results, and search
- **Tactical Board Editor** — SVG football field with drawing tools, player placement, formations (4-3-3, 4-4-2, 3-5-2), multi-scene management, and undo/redo
- **Video Analysis Editor** — Video playback with time-based event tagging and linked tactical boards
- **Panel / Tag System** — Customizable, color-coded event categories
- **AI Football Analyst** — Multi-turn chat (`general`, `clip`, `board` contexts) backed by an LLM
- **Auth Flow** — Email/password with OTP verification and password reset (JWT in httpOnly cookies)
- **Profile & Settings** — Avatar upload with cropping, dark/light mode

## Architecture

```
Browser ──▶ frontend (Next.js)  ──server-side fetch──▶  backend (Express)  ──▶  MongoDB
                                          │
                                          └──▶  LLM provider, AWS S3 / Cloudinary
```

The browser only talks to the Next.js server. All calls to the API are made server-side via the `API_URL` environment variable, so the backend never needs to be publicly exposed in a Docker deployment.

## Quick Start (Docker)

The fastest way to run the whole stack — frontend, backend, and MongoDB — with a single command:

```bash
# 1. Provide backend secrets (see backend/.env.example)
cp backend/.env.example backend/.env

# 2. (optional) Provide frontend LLM config (see frontend/.env.example)
cp frontend/.env.example frontend/.env

# 3. Build and start everything
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:4000 |
| Backend | http://localhost:3000 |
| MongoDB | bundled `mongo:7` container (persistent `mongo-data` volume) |

Ports are overridable with `FRONTEND_PORT` and `BACKEND_PORT`. By default the backend connects to the bundled MongoDB; set `MONGO_DB_URI` in `backend/.env` to use MongoDB Atlas or any external instance instead.

## Local Development (without Docker)

Run each app in its own terminal.

**Backend** (defaults to port 3000):

```bash
cd backend
npm install
cp .env.example .env   # fill in MONGO_DB_URI, JWT_SECRET, etc.
npm run dev
```

**Frontend** (Next.js dev server, port 3000):

```bash
cd frontend
npm install
echo "API_URL=http://localhost:3000" > .env   # point at the backend
npm run dev
```

## Environment Variables

### Backend (`backend/.env`)

Key variables — see [`backend/.env.example`](backend/.env.example) for the full list:

| Variable | Description |
|---|---|
| `MONGO_DB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret for signing auth tokens |
| `PORT` | API port (default `3000`) |
| `FRONTEND_URL` | Allowed frontend origin |
| `SMTP_*` / `RESEND_API_KEY` | Email delivery (OTP, password reset) |
| `CLOUDINARY_*` | Image uploads |
| `AWS` / S3 credentials | Video clip storage |
| `REDIS_URL` / `REDIS_Token` | Upstash Redis |
| `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL` | AI analyst config |

### Frontend (`frontend/.env`)

See [`frontend/.env.example`](frontend/.env.example):

| Variable | Description |
|---|---|
| `API_URL` | Backend API base URL (e.g. `http://backend:3000` in Docker, `http://localhost:3000` locally) |
| `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL` | LLM config for the AI chat route |

## API Overview

The backend mounts the following routers (see [`backend/src/index.js`](backend/src/index.js)):

| Base path | Purpose |
|---|---|
| `GET /health` | Health check |
| `/api/auth` | Register, login, email verification, password reset |
| `/api/profile` | User profile and avatar |
| `/api/match` | Match CRUD |
| `/api/tag` | Event tags and clips |
| `/api/panel` | Panel / tag categories |
| `/api/board` | Tactical boards |
| `/api/llm` | AI chat (general / clip / board) |

More detail in [`backend/docs/`](backend/docs/) — including `match-endpoints.md`, `llm-and-aws-flow.md`, and a Postman collection.

## Project Structure

```
tactos/
├── docker-compose.yml      # Runs frontend + backend + MongoDB together
├── backend/                # Express REST API (see backend/README.md)
│   ├── src/
│   │   ├── controllers/  routes/  services/  models/
│   │   ├── middlewares/  config/  utils/
│   │   └── index.js        # App entrypoint
│   └── docs/               # API docs & Postman collection
└── frontend/               # Next.js web client (see frontend/README.md)
    └── src/
        ├── app/            # App Router pages & API routes
        ├── components/     # TacticalBoard, video-editor, ui, ...
        ├── lib/  stores/  hooks/  validation/  types/
        └── middleware.ts   # Auth guard
```

For app-specific details, see [`frontend/README.md`](frontend/README.md) and [`backend/README.md`](backend/README.md).
