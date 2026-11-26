# PORTFOLIO-WEB — Portfolio with 3D and Motion (Next.js)

A personal portfolio website built with Next.js 14 and React 18. It uses Spline for interactive 3D scenes, GSAP and Framer Motion for animation, and is organised with an `app/` directory for pages and a `components/` folder for reusable sections.

## Tech stack

- Next.js 14 (App Router, `app/` directory) + React 18
- Spline (`@splinetool/react-spline`) for 3D scenes
- GSAP and Framer Motion for animation
- JavaScript (`app/page.js`, `app/layout.js`, `app/globals.css`)

## How to run

```bash
git clone https://github.com/ApnaShashank/PORTFOLIO-WEB.git
cd PORTFOLIO-WEB
npm install
npm run dev
```

Open http://localhost:3000 in your browser. Other scripts:

```bash
npm run build  # production build
npm start      # run the production build
npm run lint   # lint
```

## Project structure

- `app/` — Next.js pages and layout (`page.js`, `layout.js`, `globals.css`)
- `components/` — reusable UI components
- `public/` — static assets

## Author

**Shashank Gupta** — [GitHub](https://github.com/ApnaShashank) · [Portfolio](https://shashankqoder.vercel.app)
