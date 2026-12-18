# Personal Portfolio

My personal portfolio website, built with **Next.js**, **TypeScript** and **Tailwind CSS**, with animations in **Framer Motion**.

🔗 **Live site:** https://personal-portfolio-gamma-rouge-28.vercel.app

## Sections

- **Hero**: introduction with links to GitHub and LinkedIn
- **About** and **Education**
- **Skills**
- **Projects**
- **Certifications**
- **Contact**

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js (App Router), React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Animation | Framer Motion, Lenis (smooth scrolling) |
| Icons | Lucide React, React Icons |
| Hosting | Vercel |

## Project structure

```
src/
├── app/                 # Next.js App Router: layout, page, global styles
├── components/
│   ├── layout/          # Navbar, Footer, SmoothScroll
│   ├── sections/        # Hero, About, Education, Skills, Projects, Certifications, Contact
│   └── ui/              # Shared UI pieces (grid background, typewriter text)
└── lib/                 # Utility helpers
```

## Run locally

```bash
git clone https://github.com/Ashika-valencia/Personal-Portfolio.git
cd Personal-Portfolio
npm install
npm run dev
```

Then open http://localhost:3000.
