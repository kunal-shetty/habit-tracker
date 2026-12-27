# Habitual

A habit tracker that feels like a game. Build streaks, earn XP and compete with friends.

**Live:** [habbitual.vercel.app](https://habbitual.vercel.app)

## Features

- Daily habits with templates to start from
- Streaks, streak multipliers and grace tokens
- XP, quests, rewards and achievements
- Calendar view and progress stats
- Friends and leaderboards
- Google sign-in, and installable as a PWA

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, Supabase, Framer Motion

## Getting started

```bash
git clone https://github.com/kunal-shetty/habit-tracker.git
cd habit-tracker
npm install
```

Create `.env.local` with the variables below. Then start the app:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |

The database schema is not in this repository, so you need to create the Supabase tables yourself.

## Project structure

| Path | Contents |
| --- | --- |
| `app/api` | Habits, stats, friends, quests and leaderboard routes |
| `components/habits` | Tracker screens |
| `lib/gamification-utils.ts` | XP and streak rules |
| `lib/habit-templates.ts` | Starter habits |

## Android

A small Android wrapper is in [habitual-app](https://github.com/kunal-shetty/habitual-app).
