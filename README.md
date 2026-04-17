# GalGame StoryForge

AI-Powered GalGame (Visual Novel) Generator & Runtime Engine.

## 🎮 Play Demo

Visit: [https://mumuzi2023.github.io/galgame-storyforge/](https://mumuzi2023.github.io/galgame-storyforge/)

## Features

- **Runtime Engine** — Pure static Web visual novel player (Vite + React + TypeScript + Zustand + Tailwind CSS)
  - Dialog system with typewriter effect
  - Character sprites with expressions & positioning
  - Background transitions & particle effects (sakura/rain/snow)
  - Branching choices & variable system
  - Save/Load (20 slots, localStorage)
  - BGM & voice playback
  - Settings panel (text speed, volumes)
  - Ending tracker

- **Generator Backend** — FastAPI + PostgreSQL + Redis + Volcengine Ark LLM
  - Agent-driven story analysis & script generation
  - AI character portrait generation with background removal
  - AI background scene generation
  - AI voice synthesis (Volcengine TTS)
  - Cloudflare R2 asset storage

## Quick Start

```bash
cd src/runtime
npm install
npm run dev
```

Open `http://localhost:5173/?data=/game_data.json`

## Deployment

Automated via GitHub Actions — push to `main` triggers build and deploy to GitHub Pages.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Vite + React 19 + TypeScript + Zustand + Tailwind CSS 4 |
| Backend | FastAPI + SQLAlchemy + PostgreSQL + Redis |
| LLM | Volcengine Ark (doubao-seed) |
| Image Gen | Volcengine Ark (seedream) |
| Voice | Volcengine TTS (seed-tts-2.0) |
| Storage | Cloudflare R2 |
| Deploy | GitHub Pages (static) |
