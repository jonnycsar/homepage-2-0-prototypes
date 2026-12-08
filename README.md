# Homepage 2.0 prototypes

Static pages deployed on Vercel. Each folder is its own Vercel project (Root Directory = the folder). Pushing to `main` deploys.

| Folder | Vercel project | Live URL |
|---|---|---|
| `artifacts/` | homepage-2-0-links | https://homepage-2-0-artifacts.vercel.app/ |
| `visitors-web/` | homepage-2-0-visitors-web | https://homepage-2-0-visitors-web.vercel.app/ |
| `members-web/` | homepage-2-0-9bf73d62-88d1-4925-93c3-868a37818279 | https://homepage-2-0-9bf73d62-88d1-4925-93c.vercel.app/ |

## visitors-web
Single self-contained `index.html` (images inlined). The prototype controls panel (Members Web layout) is the block near the end of `<body>`, starting with the comment `Prototype controls · Members Web layout`. `_controls-snippet.html` is a reference copy of that block; the live version is the one inside `index.html`.

Figma: [Homepage 2.0 Specs (Web)](https://www.figma.com/design/1aemc61JfHKIo6LwIiq8P3/Homepage-2.0-Specs--Web-?node-id=0-1)

## members-web
`index.html` plus `assets/` and `fonts/`. Previously built from an HTML file in Google Drive; since 8 Dec 2026 deployed from this folder. Specs it must match (checked twice a day on weekdays by a scheduled task):
- https://www.figma.com/design/1aemc61JfHKIo6LwIiq8P3/Homepage-2.0-Specs--Web-?node-id=12413-2701
- https://www.figma.com/design/1aemc61JfHKIo6LwIiq8P3/Homepage-2.0-Specs--Web-?node-id=14909-62636
