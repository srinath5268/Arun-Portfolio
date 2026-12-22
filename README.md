# Arun M — Interactive 3D Portfolio

A futuristic single-page portfolio for **Arun M**, AI & Machine Learning student at
KPR Institutions, Coimbatore. Built with React, TypeScript, Tailwind CSS, Three.js
(React Three Fiber + Drei), GSAP, Framer Motion and Lucide icons on TanStack Start.

## What is inside

| Path | Contents |
| --- | --- |
| `src/data/portfolio.ts` | Every piece of text on the site: profile, projects, skills, education, certificates |
| `src/components/portfolio/` | One component per section, plus the 3D scenes, loader, menu and cursor |
| `src/routes/index.tsx` | The page that puts the sections together |
| `src/styles.css` | Colours, fonts and effects |
| `project-repos/` | Six complete sample projects, each with source code and a README |

## Run it on your computer

You need [Node.js](https://nodejs.org) 20 or newer.

```bash
npm install
npm run dev
```

Then open the address shown in the terminal (usually http://localhost:8080).

To create a production build:

```bash
npm run build
```

## Sections

Home · About · Projects · Skills · Education · Achievements · Contact

- **Projects** open a README view with the problem statement, solution, challenges and run steps.
- **Skills** is a draggable 3D sphere; levels are honest labels, not percentages.
- **Achievements** is a certification roadmap of real courses, clearly marked as not yet earned.
- **Contact** saves messages to the project's Lovable Cloud database using the public keys in `.env`.

## Changing details

Edit `src/data/portfolio.ts`. For example, when a certificate is completed, update its entry there.
