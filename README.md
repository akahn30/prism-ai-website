# Prism AI Website

<p align="center">
  <img src="docs/branding/hero-dark.svg#gh-dark-mode-only" alt="Prism AI Website — A browser entry point for Prism AI." width="100%">
  <img src="docs/branding/hero-light.svg#gh-light-mode-only" alt="Prism AI Website — A browser entry point for Prism AI." width="100%">
</p>

**Static landing page and browser workspace preview for Prism AI.**

Built with semantic HTML, CSS, and vanilla JavaScript so you can inspect the landing page, sign-in view, and workspace layout with zero build step.

[Main Prism AI Repo](https://github.com/prismai-labs/Prism-Ai) · [Prism AI Labs Docs](https://github.com/prismai-labs/prism-docs) · [Prism Web Workspace (`pr`)](https://github.com/prismai-labs/pr)

---

[Pages](#pages) · [Quick start](#quick-start) · [Deployment](#deployment) · [Artwork](docs/branding/README.md)

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Primary landing page and product overview |
| `login.html` | Interactive demo sign-in screen |
| `workspace.html` | Interactive browser workspace preview |
| `banner.svg` | Header brand artwork |

## Quick Start

No dependencies or build tools are required. Serve the repository root over HTTP:

```bash
git clone https://github.com/akahn30/prism-ai-website.git
cd prism-ai-website
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deployment

Connect the repository root directly to a static host such as GitHub Pages or Vercel. No build command or package install step is needed.

## Security & Demo Notes

- Client-side demo state (`localStorage` and mock data) is intended strictly for UI previews, not production authentication or multi-user isolation.
- Never commit API keys or provider secrets into front-end files; handle real secrets server-side.

