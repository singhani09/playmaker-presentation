<div align="center">

# Real-Time Arbitrage System

### in Financial Markets

A latency-aware framework for detecting triangular arbitrage opportunities in decentralised cryptocurrency markets — presented as an interactive, keyboard-driven slide deck.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Static Export](https://img.shields.io/badge/Static_Export-GitHub_Pages-d7ff5f?style=for-the-badge&logo=githubpages&logoColor=black)](https://pages.github.com)

</div>

---

## Overview

This repository is a **research presentation built as a web application**. Instead of static slides, each section is a full-screen, animated scene composed with React and SVG diagrams: live-looking consoles, pipeline maps, latency timelines and performance dashboards.

The deck walks through the design of a real-time arbitrage engine — from fragmented exchange order books and graph-based cycle detection, through a strict latency budget and cost-aware execution, to walk-forward validation and measured results.

<div align="center">
<table>
<tr>
<td align="center" width="33%">
<h2>‹100µs</h2>
<sub>End-to-end detection target</sub>
</td>
<td align="center" width="33%">
<h2>99.41%</h2>
<sub>True positive rate</sub>
</td>
<td align="center" width="33%">
<h2>15.2%</h2>
<sub>Annual return, walk-forward validated</sub>
</td>
</tr>
</table>
</div>

## Highlights

- **Ten carefully composed slides** — hero, market problem, detection principle, architecture, detection engine, latency budget, cost-aware execution, validation, results and conclusion.
- **Presentation-grade UX** — scroll-snap navigation, keyboard shortcuts, slide-index progress rail, an overview grid, and fullscreen mode.
- **Data-driven content** — metrics, pipeline stages, latency breakdowns and validation windows live in a single typed data module, so numbers can be updated in one place.
- **Custom visual language** — dark terminal-inspired palette, four typographic voices (display, sans, mono, editorial), animated backdrops and schematic diagrams drawn in code.
- **Fully static** — exported to plain HTML/CSS/JS and deployed to GitHub Pages with no server or image-optimisation dependency.
- **Print friendly** — UI chrome is excluded from printing, so slides can be exported to PDF.

## The Deck

| # | Slide | What it covers |
|:-:|-------|----------------|
| 01 | **Hero** | Title, headline metrics and a live arbitrage console preview |
| 02 | **Market Problem** | Exchange fragmentation, fleeting mispricings and disappearing profit |
| 03 | **Triangular Arbitrage** | The three-pair cycle and the cost waterfall from gross gain to net profit |
| 04 | **System Architecture** | Nine modules from ingestion to compliance, with risk gates |
| 05 | **Detection Engine** | Currencies as nodes, pairs as log-weighted edges, profitable cycles |
| 06 | **Latency Budget** | A deterministic 80µs execution trace, stage by stage |
| 07 | **Cost-Aware Execution** | Fee and slippage modelling before an order is ever placed |
| 08 | **Validation Framework** | Twelve walk-forward windows with embargo periods |
| 09 | **Performance Results** | Benchmark comparison against threshold, Bellman–Ford and random baselines |
| 10 | **Conclusion** | Core thesis, future directions and Q&A |

## Tech Stack

| Layer | Choice |
|-------|--------|
| Framework | [Next.js 16](https://nextjs.org) App Router with static export |
| UI | [React 19](https://react.dev), [Tailwind CSS 4](https://tailwindcss.com) |
| Language | TypeScript (strict) |
| Icons | [lucide-react](https://lucide.dev) |
| Fonts | Archivo, IBM Plex Sans, JetBrains Mono, Source Serif 4 via `next/font` |
| Diagrams | Hand-built SVG and CSS components — no charting library |
| Hosting | GitHub Pages via GitHub Actions |

## Getting Started

**Requirements:** Node.js 20+ (the workflow uses Node 22) and npm.

```bash
# install dependencies
npm install

# start the development server
npm run dev
```

Open **http://localhost:3000**.

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Build the static site into `out/` |
| `npm run build:pages` | Build with the package name as the GitHub Pages base path |
| `npx serve out` | Preview the static export locally |

## Presenting

| Action | Control |
|--------|---------|
| Next slide | `↓` / `PageDown` / on-screen chevron |
| Previous slide | `↑` / `PageUp` / on-screen chevron |
| First / last slide | `Home` / `End` |
| Slide overview | Grid button |
| Close overview | `Esc` |
| Fullscreen | Expand button |
| Jump to a slide | `#slide-4` in the URL |

On small screens the deck falls back to normal vertical scrolling.

## Project Structure

```
app/
├── layout.tsx              # Fonts, metadata and global shell
├── page.tsx                # The ten slides, composed in order
└── globals.css             # Design tokens, animations, scroll snap, print rules
components/
├── presentation/           # Keyboard nav, progress rail, controls, slide wrapper
├── diagrams/               # SVG/CSS diagrams for each slide
├── previews/               # Terminal-style console previews
├── backgrounds/            # Hero and per-slide atmospheric backdrops
└── ui/                     # MetricCard, StatusBadge, ConsolePanel, labels
data/
└── presentation.ts         # All copy-adjacent content: slides, metrics, stages, authors
types/
└── presentation.ts         # Shared interfaces for the deck data
```

### Updating the Numbers

Nearly every figure in the deck is imported from `data/presentation.ts`. To change a metric, a pipeline stage, a latency segment or a validation window, edit that file — the diagrams and cards re-render from it. Display copy lives alongside each slide in `app/page.tsx`.

## Deployment

Pushing to `main` triggers the workflow in `.github/workflows/deploy-pages.yml`, which builds the static export and publishes `out/` to GitHub Pages.

**One-time setup:**

1. Push the repository to GitHub.
2. Open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow manually via `workflow_dispatch`).

The workflow sets `NEXT_PUBLIC_BASE_PATH` to `/playmaker-presentation`. If your repository has a different name, update that value in the workflow so assets resolve correctly. To preview the Pages build locally:

```bash
npm run build:pages
```

The result is written to `out/`, using the package name as the base path. Serve it with `npx serve out`.

## Authors

**Raif Salauddin Mondal** · **Animesh Kumar Singh**

<div align="center">
<sub><em>"Foundation for Low-Latency Quantitative Finance Systems"</em></sub>
</div>
