# Homepage 2.0 prototypes

Static pages deployed on Vercel. Each folder is its own Vercel project (Root Directory = the folder). Pushing to `main` deploys.

| Folder | Vercel project | Live URL |
|---|---|---|
| `artifacts/` | homepage-2-0-links | https://homepage-2-0-artifacts.vercel.app/ |
| `visitors-web/` | homepage-2-0-visitors-web | https://homepage-2-0-visitors-web.vercel.app/ |

## visitors-web
Single self-contained `index.html` (images inlined). The prototype controls panel (Members Web layout) is the block near the end of `<body>`, starting with the comment `Prototype controls · Members Web layout`. `_controls-snippet.html` is a reference copy of that block; the live version is the one inside `index.html`.

Figma: [Homepage 2.0 Specs (Web)](https://www.figma.com/design/1aemc61JfHKIo6LwIiq8P3/Homepage-2.0-Specs--Web-?node-id=0-1)
