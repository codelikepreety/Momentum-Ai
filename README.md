# ✨ Momentum AI

<p align="center">
  <strong>An AI-powered habit tracker built to turn small daily actions into lasting momentum.</strong>
</p>

<p align="center">
  <a href="https://momentum-ai-flax.vercel.app/">Live demo</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="#run-locally">Run locally</a>
</p>

![Momentum AI landing page](assets/landing-page.png)

## About

Momentum AI is a full-stack habit-tracking experience that pairs clean daily planning with thoughtful AI guidance. Track routines, protect streaks, spot patterns in your progress, and get encouragement that is grounded in your own activity.

## Features

- **Daily habit tracking** — Add habits and check them off with clear progress indicators.
- **Streaks and recovery** — Celebrate consistency and get a gentle comeback plan when a streak breaks.
- **Insightful statistics** — Explore weekly and monthly activity through charts, heatmaps, and category views.
- **AI coaching** — Receive weekly reports, habit suggestions, morning motivation, and in-app coaching.
- **Personal dashboard** — Keep today’s priorities, performance, and momentum in one focused view.
- **Light and dark themes** — A polished interface that feels comfortable at any time of day.

## Preview

<p align="center">
  <img src="assets/login-page.png" alt="Momentum AI sign-in page" width="720" />
</p>

> Screenshots were captured from a local run of the project using only the public interface. No account details, environment files, API keys, or private data are included.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React, Vite, React Router, Tailwind CSS |
| UI & data visuals | Lucide icons, Recharts, canvas-confetti |
| Backend | Node.js, Express, MongoDB, Mongoose |
| Authentication | JSON Web Tokens, bcryptjs |
| AI integration | Google GenAI |

## Run locally

Clone the repository, then install and start the frontend:

```bash
cd frontend/ai-habit-tracker-ui-boilerplate-code
npm install
npm run dev
```

The app will be available at the local URL printed by Vite.

For full-stack development, install the backend dependencies separately and configure its service credentials privately in your local environment. Do not commit `.env` files or credentials to GitHub.

## Project structure

```text
Momentum-Ai-main/
├── frontend/                 # React + Vite client
│   └── ai-habit-tracker-ui-boilerplate-code/
│       └── src/
│           ├── components/   # Dashboard and UI building blocks
│           ├── pages/        # Landing, auth, habits, stats, insights
│           └── context/      # Authentication and theme state
└── backend/                  # Express API and database models
    ├── controllers/
    ├── middleware/
    ├── models/
    └── routes/
```

## Live site

Try Momentum AI here: **[momentum-ai-flax.vercel.app](https://momentum-ai-flax.vercel.app/)**

---

<p align="center">Made for better routines, one check-in at a time. 🌱</p>
