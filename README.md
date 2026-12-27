<p align="center">
  <img src="banner.svg" width="100%" alt="Prism AI site banner">
</p>

<h1 align="center">Prism AI Website</h1>

<p align="center">
  <strong>Zero-build static preview of the Prism AI landing page and browser workspace.</strong><br>
  Part of the <a href="https://github.com/clearcut-labs">Clearcut Labs</a> ecosystem
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Build-Zero_Dependencies-10b981?style=flat-square" alt="Zero Dependencies"></a>
  <a href="https://github.com/clearcut-labs/Prism-Ai"><img src="https://img.shields.io/badge/Product-Prism_AI-7c3aed?style=flat-square" alt="Prism AI"></a>
</p>

<p align="center">
  <a href="#explore-the-site">Pages</a> •
  <a href="#quick-start">Quickstart</a> •
  <a href="#deployment">Deployment</a> •
  <a href="https://github.com/clearcut-labs/Prism-Ai">Prism AI (Windows)</a> •
  <a href="https://github.com/clearcut-labs/prism-docs">Docs Hub</a>
</p>

---

## Explore the Site

| Page | What to inspect |
| --- | --- |
| [Landing page](index.html) | Product positioning and entry points |
| [Demo sign-in](login.html) | Interactive sign-in preview |
| [Workspace](workspace.html) | Browser workspace layout and interactions |

> This static site is a separate preview. For the packaged Windows applications, use **[Prism AI](https://github.com/clearcut-labs/Prism-Ai)**. For the React + Vite workspace, see **[pr](https://github.com/clearcut-labs/pr)**.

---

## Quick Start

No dependencies or build tools are required. Serve the repository root over HTTP:

```bash
git clone https://github.com/akahn30/prism-ai-website.git
cd prism-ai-website
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## Deployment & Demo Notes

<details>
  <summary><strong>Static Hosting & Client-Side Demo Security Notes</strong></summary>

  - **Deployment:** Connect the repository root directly to GitHub Pages or Vercel — no build command or package install step is needed.
  - **Demo state:** Client-side demo state uses `localStorage` and simulated sign-in; do not enter production credentials or sensitive keys.

</details>

---

<p align="center">
  <sub>Built by <a href="https://github.com/akahn30">@akahn30</a> · <a href="https://github.com/clearcut-labs">Clearcut Labs</a></sub>
</p>
