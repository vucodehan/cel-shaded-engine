# Cel-Shaded 3D Animation & Explainer Engine

> **Note:** Archived v0.1 early prototype. The current production engine is private — reach out for live demos or commercial inquiries.

<img src="docs/media/lipsync.gif" width="420" alt="Cel-shaded 3D character speaking and turning.">

## About the Current Production Engine
An end-to-end AI-powered 3D cel-shaded animation and interactive storytelling pipeline built for solo studio-grade production, featuring:

- Full cel-shaded 3D animation engine with real cloth and Newtonian physics
- Animated character faces with voice cloning and lip-sync
- Built-in 3D graphic explainers with full narration
- Native GPU rendering engine for fast, parallel video generation
- Multi-language voice dubbing, subtitles, and automated Shorts/Reels creation

## Demo & Inquiries
- **Latest sample output:** [LinkedIn Demo Post](https://lnkd.in/p/g3AEk-MB)
- **Portfolio:** [hanvu.si](https://hanvu.si)
- **Contact:** Reach out via LinkedIn for live demos, custom pipelines, or commercial inquiries.

## Open-Source Supporting Tools
While the core engine is private, several standalone film & QA utilities from the surrounding workflow are public:
- [`syncnet-lipsync-scorer`](https://github.com/vucodehan/syncnet-lipsync-scorer) — Rank talking-face takes by lip-sync confidence, on the CPU
- [`resolve-shot-notes`](https://github.com/vucodehan/resolve-shot-notes) — Shot notes in DaVinci Resolve that come back as a new take
- [`depth-map-converter`](https://github.com/vucodehan/depth-map-converter) — Turn a video into a depth map with one gray scale for the whole clip
- [`howie-and-bev-pipeline`](https://github.com/vucodehan/howie-and-bev-pipeline) — One command turns a finished episode folder into a verified DaVinci Resolve project