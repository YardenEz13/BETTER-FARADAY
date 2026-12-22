# Faraday

Adaptive math practice for Israeli high-school students, in Hebrew (RTL). Formerly Cobalt Apollo.

## Features

- **Adaptive practice:** question difficulty follows the student's mastery of each topic.
- **AI tutor ("Michael Faraday"):** hints, solution steps and homework help, through a server-side Gemini proxy.
- **Math input and proofs:** a formula keypad and a step-by-step proof interface for 5-unit topics.
- **Motivation:** XP, streaks and a leaderboard.
- **Teacher view:** classroom progress, homework and weekly digests.

## Stack

React 18, TypeScript and Vite; Convex for the database and backend functions; KaTeX and MathLive for math;
Framer Motion and GSAP for motion. Icons are in-house (`src/components/electric`).

## Getting started

```bash
npm install
npx convex dev          # connects a dev deployment and writes .env.local; keep it running
```

In a second terminal, seed a new deployment once, then start the app:

```bash
npx convex run seedTopics:seedTopics
npx convex run seedBagrut:seedBagrutQuestions
npx convex run seedGeometry:seedGeometryProof
npx convex run seedGeometryQuestions:addGeometryQuestions
npm run dev
```

The AI features need a key on the deployment: `npx convex env set GEMINI_API_KEY <key>`.

## More

- [DESIGN.md](DESIGN.md): the design language
- [docs/deploy.md](docs/deploy.md): production deployment
- [docs/pilot-plan.md](docs/pilot-plan.md): pilot status and open gaps
