<div align="center">

# 🎮 Play2Learn — STEM Adventures

### Gamified STEM learning for rural students — missions, experiments and achievements, in English, Hindi and Telugu

**🏆 Built during a hackathon using vibe coding — rapid AI-assisted prototyping to go from idea to working app fast.**

**🚀 [Live Demo](https://play2learn-two.vercel.app/)**

</div>

---

## About

Play2Learn is a hackathon project built with vibe coding (AI-assisted development). It is a gamified STEM learning web app aimed at rural students with limited internet and devices, designed to work offline-first in concept and in three languages — English, Hindi and Telugu.

This is a hackathon prototype, not a production product — the goal was to build a complete, working learning experience quickly and learn by shipping it.

## ✨ Features (from the app)

- 🎯 **Missions** — gamified STEM quests with coins, XP and levels
- 🧪 **Experiments** — interactive science experiments
- 🏅 **Achievements** — badges and progress tracking
- 🏆 **Competition** — leaderboards and challenges
- 📊 **Student dashboard** — progress, streaks and next missions
- 🍎 **Teacher dashboard** — class progress view for teachers
- 🌐 **Multilingual UI** — English / Hindi / Telugu language switcher
- 🔐 **Login & signup** pages

## 🛠️ Tech stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Genkit](https://img.shields.io/badge/Genkit-AI-4285F4?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

Next.js 15, React 18, TypeScript, Tailwind CSS, Radix UI / shadcn-style components, Firebase, Genkit, Recharts, Framer Motion, Zod and React Hook Form (see `package.json`).

## ▶️ Getting started

```bash
git clone https://github.com/Shreyas2354/play2learn.git
cd play2learn
npm install
npm run dev
```

The dev script runs Next.js with Turbopack on port 9002 (`next dev --turbopack -p 9002`), so open http://localhost:9002 after starting it.

Other scripts: `npm run build`, `npm run start`, `npm run lint`, `npm run typecheck`.

## 📁 Project structure

```text
src/
  app/            # Next.js App Router pages
    (app)/        # dashboard, missions, experiments,
                  # achievements, competition, teacher-dashboard
    login/  signup/
  components/     # UI components
  hooks/          # React hooks
  lib/            # utilities and data
  ai/             # Genkit AI setup
docs/             # project docs
```

## 👤 Author

**Mudhalkar Shreyas** — B.Tech CSE (Data Science) '27, Hyderabad

[GitHub](https://github.com/Shreyas2354) · [LinkedIn](https://www.linkedin.com/in/mudhalkar-shreyas) · [Email](mailto:mudhalkarshreyas23@gmail.com)
