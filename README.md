# ORBITRA — Project Zenith: The Celestial Eye

> Real-time space surveillance command center. Discover what exists directly above any point on Earth.

![ORBITRA](https://img.shields.io/badge/status-LIVE-00E676?style=flat-square) ![Version](https://img.shields.io/badge/version-0.9.1-00F5FF?style=flat-square)

## Features

- 🌍 **Interactive 3D Globe** — Click any point on Earth to set your target coordinates. Drag to rotate, scroll to zoom.
- 🛸 **ISS Live Tracking** — Real-time ISS position, altitude, velocity, and crew manifest.
- 🔭 **Zenith Engine** — Computes your local sidereal time, zenith RA/Dec, and nearest constellation.
- 🪐 **Planetary Telemetry** — Live elevation/azimuth for all visible planets from your location.
- 🛰️ **Satellite Tracker** — Live multi-orbit tracking of LEO/MEO/GEO constellations with filtering.
- ☀️ **Space Weather** — Real-time Kp index, solar wind speed, IMF Bz, aurora probability.
- 📡 **Live Event Feed** — Streaming alerts for launches, solar events, geomagnetic storms, and more.
- 📊 **Telemetry Charts** — Animated Kp index, ISS altitude, and visibility score panels.

## Tech Stack

- **React 19** + **TypeScript**
- **TanStack Router** + **TanStack Start** (file-based routing, SSR)
- **TanStack Query** for live data fetching
- **Three.js** for the procedural 3D globe (custom GLSL shaders, no texture files)
- **Framer Motion** for animations
- **Recharts** for telemetry charts
- **Tailwind CSS v4** with custom space design tokens
- **Zustand** for global state
- **shadcn/ui** component library

## Pages

| Route | Description |
|---|---|
| `/` | Landing page with animated orbit rings |
| `/observatory` | Main command center with globe + all panels |
| `/tracker` | Dedicated satellite tracker + space weather |

## Getting Started

```bash
# Install dependencies
npm install   # or: bun install

# Start development server
npm run dev   # or: bun dev

# Build for production
npm run build
```

## Data Sources

- **ISS Position**: [wheretheiss.at](https://api.wheretheiss.at/v1/satellites/25544) (5s refresh)
- **ISS Crew**: [open-notify.org](https://api.open-notify.org/astros.json)
- **Space Weather**: Synthetic simulation based on real formulas (Kp, solar wind, aurora models)
- **Astronomy**: Custom lightweight implementation — Julian dates, GMST, LST, sub-solar point, constellation matching

## Architecture

```
src/
├── components/
│   ├── Globe.tsx          # Three.js procedural Earth globe
│   ├── Starfield.tsx      # Canvas2D animated starfield
│   └── panels/
│       ├── AlertCenter.tsx       # Live event feed
│       ├── CommandBar.tsx        # Top navigation + location search
│       ├── ISSPanel.tsx          # ISS telemetry panel
│       ├── ObjectTelemetry.tsx   # Planetary elevation/azimuth
│       ├── SatelliteTracker.tsx  # Multi-orbit satellite list
│       ├── SpaceWeather.tsx      # Kp/solar wind/aurora panel
│       ├── TelemetryCharts.tsx   # Recharts data visualization
│       └── ZenithRadar.tsx       # Zenith coordinates + radar display
├── lib/
│   ├── api/iss.ts         # ISS/crew API hooks
│   └── astro.ts           # Astronomy math (no external deps)
├── routes/
│   ├── __root.tsx         # App shell + QueryClient provider
│   ├── index.tsx          # Landing page
│   ├── observatory.tsx    # Main observatory
│   └── tracker.tsx        # Satellite tracker page
└── store/
    └── orbitra.ts         # Zustand store (location, time)
```

## License

MIT
