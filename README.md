# PulseFit — Fitness & Workout Tracking Platform

A full-stack fitness and workout tracking web application built with **React**, **Vite**, **Tailwind CSS**, **Node.js**, **Express**, and **MongoDB**, featuring optional **Google Gemini** workout/meal recommendations with a deterministic rule-based fallback.

---

## Project Overview & Purpose

PulseFit is an AI-assisted full-stack web development project created as a final-year project to combine workout logging, nutrition and macro tracking, body metrics, goal management, streaks/achievements, and interactive progress charts inside one responsive web application with JWT authentication and a RESTful API.

---

## Main Features

- **Authentication & User Profile:** Register, login, logout, token refresh, forgot/reset password flows, profile editing, avatar upload, full JSON data export, and account deletion.
- **Workout Tracking:** 120+ exercise library, live workout logger (sets, reps, weight, RPE, rest timer), reusable routines (6 prebuilt + custom), automatic personal record detection, and paginated workout history.
- **Nutrition & Hydration:** Food diary (breakfast, lunch, dinner, snacks), food search modal with 200+ seeded foods (including Indian foods), custom food creation, macro progress rings, and daily water logging.
- **Body Metrics & Progress Photos:** Weight, body-fat percentage, and body measurements logged over time, plus multipart photo uploads via Multer with gallery previews and deletion cleanup.
- **Goals, Streaks & Achievements:** Custom goals (weight, workout frequency, lift targets, steps, water), rest-day-aware streak tracking, unlocked achievement badges, and activity heatmaps.
- **AI Recommendations (with Rule-Based Fallback):** Personalized weekly workout plans, macro-aware meal suggestions, progress insights, and daily motivational quotes.
- **UX & PWA Features:** Dark/light themes, responsive desktop sidebar and mobile bottom navigation, `Ctrl+K` command palette, offline banner, and web app manifest/service worker assets.

---

## Technologies Used

### Frontend (`client/`)

| Technology | Purpose |
|---|---|
| React 18 & Vite | UI framework and dev/build toolchain |
| React Router v6 | Client-side routing |
| Tailwind CSS | Responsive styling and dark/light theme |
| Zustand & TanStack Query | Client state and server-state caching |
| React Hook Form + Zod | Form handling and schema validation |
| Axios | HTTP client wired to `/api/v1` |
| Recharts | Charts and data visualizations |
| Framer Motion | UI transitions and micro-interactions |
| Lucide React & React Hot Toast | Icons and notifications |

### Backend (`server/`)

| Technology | Purpose |
|---|---|
| Node.js & Express 4 | REST API mounted at `/api/v1` (14 domain routers) |
| MongoDB & Mongoose 8 | Document database and ODM (12 models) |
| JWT (`jsonwebtoken`) & `bcryptjs` | Authentication (httpOnly cookies) and password hashing |
| Helmet, CORS, `express-rate-limit` | HTTP security headers and request limiting |
| `express-mongo-sanitize`, `xss-clean`, `express-validator` | Input sanitization and validation |
| Multer & `node-cache` | Image uploads and 10-minute AI response caching |
| `@google/generative-ai` | Optional Google Gemini (`gemini-1.5-flash`) integration |
| Jest, Supertest & `mongodb-memory-server` | Automated API and logic test suites |

---

## AI Clarification

It is important to distinguish **in-app AI features** from **development assistance**:

- **In-App AI Features (`server/src/services/aiService.js`):** Optional Google Gemini (`gemini-1.5-flash`) generates structured weekly workout schedules, daily meal suggestions, and progress insights. Every call is protected by a 10-minute `node-cache` layer and a 3-calls/hour per-user rate limit. Whenever `GEMINI_API_KEY` is absent, invalid, rate-limited, or returns malformed JSON, PulseFit falls back automatically to deterministic templates built from MongoDB `Exercise` and `Food` records.
- **AI-Assisted Development:** AI coding tools were used to help scaffold and iterate on application code and documentation, alongside manual debugging, validation fixes, and automated testing.

---

## Frontend & Backend Architecture

- **Frontend Architecture:** Vite serves the React SPA on `http://localhost:5173` and proxies `/api` and `/uploads` requests to `http://127.0.0.1:5000` (`client/vite.config.js`). Route layouts split public/auth screens from authenticated workspace pages under `client/src/pages/app/`.
- **Backend Architecture:** Express mounts health check (`GET /api/v1/health`) and 14 sub-routers under `/api/v1` (`auth`, `users`, `exercises`, `workouts`, `routines`, `nutrition`, `water`, `body`, `goals`, `achievements`, `progress-photos`, `personal-records`, `ai`), backed by controllers, services (`aiService`, `authService`, `achievementService`, `statsService`, `streakService`), and centralized error handling.
- **Database:** MongoDB stores 12 Mongoose collections (`User`, `Exercise`, `Workout`, `Routine`, `Food`, `FoodLog`, `WaterLog`, `BodyMetric`, `Goal`, `Achievement`, `ProgressPhoto`, `PersonalRecord`). See [`docs/SCHEMA.md`](docs/SCHEMA.md) for relationships and indexes.

---

## Project Structure

```text
pulsefit/
├── package.json                  # Root helper scripts (dev, build, seed, test)
├── README.md
├── BUGFIX_REPORT.md              # QA and bugfix notes
├── docs/
│   ├── APP_GUIDE.md              # Extended API endpoint reference & notes
│   ├── SCHEMA.md                 # MongoDB schema & relationships
│   ├── USER_FLOW.md              # Application user journeys
│   └── PROJECT_REPORT.md         # Academic project report
├── client/                       # React + Vite frontend
│   ├── public/                   # PWA manifest, service worker, icons
│   ├── src/
│   │   ├── components/           # Shared UI and feature modals/widgets
│   │   ├── hooks/                # Data and workout hooks
│   │   ├── layouts/              # AppLayout & PublicLayout
│   │   ├── lib/api.js            # Axios instance
│   │   ├── pages/                # Landing, onboarding, auth, and app pages
│   │   ├── services/             # API service modules
│   │   ├── store/                # Zustand auth & theme stores
│   │   └── utils/                # Date, fitness, formatting & image URL helpers
│   ├── .env.example
│   ├── vite.config.js
│   └── package.json
└── server/                       # Node.js + Express backend
    ├── scripts/                  # seed.js, seedExercises.js, seedFoods.js, dbServer.js
    ├── src/
    │   ├── config/               # db.js & constants.js
    │   ├── controllers/          # 13 domain controllers
    │   ├── middleware/           # auth, errorHandler, upload, validate
    │   ├── models/               # 12 Mongoose models
    │   ├── routes/               # /api/v1 root and domain routers
    │   ├── services/             # AI, auth, achievements, stats, streaks
    │   └── utils/                # apiResponse, cache, fitness helpers
    ├── tests/                    # 5 Jest + Supertest suites
    ├── uploads/                  # Local uploaded images (gitignored)
    ├── .env.example
    └── package.json
```

---

## Prerequisites

- **Node.js 18+** and `npm`
- **MongoDB** (local installation or MongoDB Atlas free cluster) — `server/src/config/db.js` also includes an embedded `mongodb-memory-server` fallback for local testing/development when no standalone `mongod` is running
- **Git**

---

## Installation & Local Development Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Abusufiyan01/pulsefit.git
   cd pulsefit
   ```

2. **Install dependencies (root, server, and client):**

   ```bash
   npm run install:all
   ```

3. **Configure environment variables:**

   ```bash
   cp server/.env.example server/.env
   cp client/.env.example client/.env
   ```

   Edit `server/.env` and set strong random values for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` (never commit `.env` files).

4. **Seed sample data (exercises, foods, routines, and demo account):**

   ```bash
   npm run seed
   ```

5. **Start both frontend and backend locally:**

   ```bash
   npm run dev
   ```

   - **Frontend:** `http://localhost:5173`
   - **Backend API:** `http://localhost:5000/api/v1`

---

## Environment Variables

### Server (`server/.env`)

| Variable | Required | Description |
|---|---|---|
| `NODE_ENV` | Yes | `development` or `production` |
| `PORT` | No | Express server port (default: `5000`) |
| `MONGODB_URI` | Yes | MongoDB connection string (e.g., `mongodb://localhost:27017/pulsefit`) |
| `JWT_ACCESS_SECRET` | Yes | Secret for signing access tokens |
| `JWT_REFRESH_SECRET` | Yes | Secret for signing refresh tokens |
| `CLIENT_URL` | Yes | Allowed frontend origin for CORS (e.g., `http://localhost:5173`) |
| `GEMINI_API_KEY` | No | Optional Google Gemini API key (rule-based fallback is used if omitted) |

### Client (`client/.env`)

| Variable | Required | Description |
|---|---|---|
| `VITE_API_URL` | No | API base path (default in `.env.example`: `/api/v1`) |

---

## Database Setup & Seeding

PulseFit uses MongoDB with Mongoose, so schema migrations are not required. Run `npm run seed` from the repository root (or `cd server && node scripts/seed.js`) to populate:

- 120+ exercises
- 200+ foods (including Indian foods)
- 6 prebuilt workout routines
- Sample workout logs, food logs, body metrics, and achievements for local exploration

---

## Available Scripts & Verification

| Command | Description |
|---|---|
| `npm run dev` | Run backend API and Vite frontend concurrently |
| `npm run dev:server` | Run Express backend only |
| `npm run dev:client` | Run React/Vite frontend only |
| `npm run build` | Build production frontend bundle (`client/dist`) |
| `npm run seed` | Seed MongoDB with sample exercises, foods, and history |
| `npm test` | Run Jest + Supertest backend suites (`server/tests/`) |
| `cd client && npm run lint` | Run Oxlint static checks on frontend code |

---

## Additional Documentation

- [`docs/APP_GUIDE.md`](docs/APP_GUIDE.md) — Complete REST API endpoint reference and troubleshooting notes
- [`docs/SCHEMA.md`](docs/SCHEMA.md) — MongoDB collections, fields, and indexes
- [`docs/USER_FLOW.md`](docs/USER_FLOW.md) — Core user workflows
- [`BUGFIX_REPORT.md`](BUGFIX_REPORT.md) — Bugfix log and QA checklist

*(Note: No application screenshots are currently stored in this repository.)*
