<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Agent Watch

One calm place to see every AI agent at work. Stop the risky ones before harm is done, keep them on policy, and retire the ones nobody needs.

**Unofficial concept.** Not affiliated with, or endorsed by, IBM. No IBM logos or brand assets are used. The interface follows IBM's public, open-source Carbon Design System and uses the open IBM Plex typeface. The bank, people, agents and numbers in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype, one self-contained HTML file |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Desktop shows the control room; screens 600px wide or less open the phone flow full screen. A Desktop/Phone switch sits in the top strip.
- `app/?embed=1`: no top strip, used inside the story page. The page's "Try it in 5 steps" drives it through `postMessage` (same origin only).
- `app/?view=overview|agents|stopped|trail|guardrails|cleanup|audit`: opens a desktop screen.
- `app/?device=phone&pview=approve|stop|digest`: opens a phone screen.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
