<p align="center"><img src=".github/assets/hero.png" alt="StreamOverlay Studio: A drag-and-drop stream overlay designer for OBS" width="100%"></p>

<div align="center">

# StreamOverlay Studio

**A drag-and-drop stream overlay designer for OBS.**

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it does

A canvas-based editor for designing Twitch/OBS stream overlays: webcam frames, chat boxes, alert
boxes, goal bars, timers, and social/sponsor banners, arranged freely on a 1920x1080 canvas. Comes
with pre-built theme templates (Techy, Racing, E-Girl, Kawaii, Cyberpunk, Retro, Minimal) and
exports the finished layout as a PNG, animated GIF, or MP4 loop for use as a broadcast overlay.

## Features

- Drag-and-drop canvas built on Konva, with move/resize/rotate, layering (bring to front / send to
  back), duplication, and arrow-key nudging
- 11 widget types: webcam frames (16:9 / 4:3), chat box, text label, alert box, event list, goal
  bar, sponsor banner, social bar, timer, stinger
- One-click theme templates that lay out a full overlay in a chosen visual style
- Per-element style controls (fill, stroke, corner radius, opacity, glow, fonts) via the right
  sidebar
- Export to PNG / GIF / MP4
- Keyboard shortcuts (delete, duplicate, deselect, nudge)

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | React 19 + TypeScript |
| Build tool | Vite |
| Canvas rendering | Konva / react-konva |
| UI components | shadcn/ui (Radix primitives) + Tailwind CSS |
| Forms/validation | react-hook-form + zod |

## Screenshots

![Editor with the Techy Dark theme placed on the canvas and the theme list](docs/screenshots/editor.png)

## Quick Start

```bash
git clone https://github.com/TheBooleanJulian/stream-overlay-studio
cd stream-overlay-studio/app
npm install
npm run dev
```

Other scripts (run from `app/`): `npm run build`, `npm run lint`, `npm run preview`.

## Project Structure

```
stream-overlay-studio/
|-- LICENSE
`-- app/
    `-- src/
        |-- components/
        |   |-- canvas/      Canvas workspace and element rendering
        |   |-- export/      Export dialog (PNG/GIF/MP4)
        |   |-- layout/      Header, left/right sidebars
        |   |-- templates/   Theme template picker
        |   `-- ui/          shadcn/ui component library
        |-- hooks/           Canvas state management
        |-- types/           Element/widget/theme type definitions
        `-- utils/           Export logic
```

## Status / Roadmap

- [x] Canvas editor with widget placement, styling, and layering
- [x] Theme templates
- [x] PNG/GIF/MP4 export
- [ ] Widget presets beyond the current 11 types

## Changelog

- **2026-07-18** — Named the app StreamOverlay Studio; cleaned up docs and merged LICENSE
- **2026-07-18** — Initial release: canvas editor, theme templates, PNG/GIF/MP4 export

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
