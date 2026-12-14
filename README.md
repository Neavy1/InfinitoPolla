<div align="center">

# Polla Infinito 2026

**World Cup 2026 prediction game built for a clothing brand: customers predict the tournament, earn points and follow a live ranking, and the brand gets weeks of conversation.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node](https://img.shields.io/badge/Node_+_Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Turnstile-F38020?style=flat-square&logo=cloudflare&logoColor=white)

</div>

## Why

A brand wanted its customers to keep coming back during the World Cup. A prediction pool ("polla") is a tradition in Colombia; this one is fair, automatic and branded, so the store does not have to score anything by hand.

## What it does

- **Full 2026 format:** 48 teams, 12 groups, best third-placed teams and the knockout bracket.
- **Predictions per phase:** group order, best thirds, each knockout round and the final four positions.
- **Fair by design:** each prediction is sent once and locked; the server closes every phase 1 minute before its first match, and every change is audited.
- **Automatic ranking:** scores are recalculated when results are loaded; leader, podium and full table refresh every minute.
- **Live scores:** synced from API-Football.
- **Admin panel:** results, group standings and a configurable scoring table.

## Architecture

| Layer | Technology | Hosting |
|---|---|---|
| Frontend | React + Vite + TailwindCSS | Netlify |
| Backend | Node + Express + Prisma | Render |
| Database | PostgreSQL | Render |
| Security | Cloudflare Turnstile, JWT, Argon2 | Cloudflare |

## Run it locally

```bash
cp .env.example .env   # DATABASE_URL, JWT_SECRET, ...
npm install
cd backend && npx prisma migrate dev --name init && npm run db:seed && cd ..
npm run dev            # web on :5173, API on :3001
```

---

Scoring rules, deployment and admin guide (Spanish): [README.es.md](README.es.md) · Author: [José Alejandro Salazar](https://neavy1.github.io/)
