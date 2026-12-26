# Prism AI Website

![Prism AI site banner](banner.svg)

**A zero-build static preview of the Prism AI landing page and workspace.** The HTML, CSS and JavaScript can be served locally to inspect the pages or deployed to a static host.

[Run locally](#quick-start) · [Page map](#explore-the-site) · [Deployment](#deployment) · [Prism AI for Windows](https://github.com/prismai-labs/Prism-Ai) · [Prism Docs](https://github.com/prismai-labs/prism-docs)

## Explore the site

| Page | What to inspect |
| --- | --- |
| [Landing page](index.html) | Product positioning and entry points |
| [Demo sign-in](login.html) | The interactive sign-in preview |
| [Workspace](workspace.html) | Browser workspace layout and interactions |

The site is a separate preview. For the packaged Windows applications and current release instructions, use the [Prism AI repository](https://github.com/prismai-labs/Prism-Ai). The [React web workspace](https://github.com/prismai-labs/pr) is maintained separately.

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
