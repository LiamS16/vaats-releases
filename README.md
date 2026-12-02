# VAATS

**VATCAN Automated Air-Traffic System** — an Electron desktop app for VATSIM controllers. VAATS is the primary ops display for position-specific screens (center, tower, terminal, FSS, and more). **EuroScope** remains the VATSIM client; the **EXCDS-Bridge** plugin syncs flight plans, targets, and strip actions between EuroScope and VAATS over localhost.

```
VAATS (home.html)  ←—— Socket.IO bridge ——→  EuroScope + EXCDS-Bridge.dll
     strips, IIDS, radar                         VATSIM, sector file, FP/target API
```

Controllers use **launcher → home**. Facility builders configure profiles in **DSC** (`dsc.html`).

## Position screens

| Screen | What you get |
| ------ | ------------ |
| **Center** | Enroute desk — **CSiT** radar + **CVIDS** bar, **EXCDS** bays, enroute footer |
| **Tower (IWP)** | Airport TWR — **NARDS** tower radar (+ SMR), tower map, **IWP** EFS strip bays, clearances |
| **Terminal (TCU)** | Approach/TCU — terminal radar + **Terminal EXCDS**; optional embedded **IWP** for one airport |
| **FSS** | FSS strip layout with tower map / CVIDS (not full TWR IWP) |
| **CTR / Combined / TMU** | Specialized layouts; same EuroScope bridge rules |

## Core modules

| Module | Role |
| ------ | ---- |
| **EXCDS** | Enroute / TCU electronic flight strips in geographic bays (handoffs, altitude, coordination) |
| **IWP** | Tower electronic flight strips (bays/modes), clearances, ground/SMR workflows |
| **CSiT** | Center/enroute radar UI (tags, menus, overlays) |
| **NARDS** | Tower radar UI; also available as dual insets via CVIDS |
| **CVIDS** | Info suite on center/tower — LOAs, maps, coordination, mode selector |
| **WDE** | Weather product view (METAR / RSC / NOTAM / SIGMET / PIREP) inside CVIDS |
| **IIDS** | Top ops bar — METARs, position picker (**index**), weather/NOTAM viewers |
| **DSC** | Facility builder editor (`dsc.html`) — fully configurable profiles (`cfg.json`: centers, TCUs, airports, overlays, LOAs, weather, IWP layouts, …) |
| **Auto-update** | Packaged builds from [LiamS16/vaats-releases](https://github.com/LiamS16/vaats-releases); launcher **Restart to update** |
| **Multi-controller sync** | Optional shared runway and strip state via **vaats-server** (profile `vaatsSync` in `cfg.json`) |

## Requirements (controllers)

- Windows x64 (packaged installer)
- [EuroScope](https://www.euroscope.hu/) with your sector file
- **EXCDS-Bridge** installed via the VAATS launcher (DLL is bundled; also available as `EXCDS-Bridge.zip` on each release)
- A facility profile under `Documents\vaats\<profile>\` (navdata AIRAC, `cfg.json`, etc.)

## Install and startup

1. Install **VAATS** from a [vaats-releases](https://github.com/LiamS16/vaats-releases) installer (`VAATS-Setup-x.y.z.exe`) or build locally (see below).
2. Start **VAATS** → use launcher **Install EXCDS-Bridge** (pick your EuroScope plugins folder) if not already installed.
3. Choose a profile in the launcher → main ops window opens.
4. Start **EuroScope** → connect to VATSIM → load your sector file → enable the EXCDS-Bridge plugin.

**Startup order matters:** VAATS must be running before you load the plugin. If EuroScope was already open, unload the plugin, start VAATS, then reload the plugin. After a VAATS app update, close EuroScope so the launcher can refresh the DLL, then reload the plugin.

Packaged builds auto-update from [vaats-releases](https://github.com/LiamS16/vaats-releases). When an update is ready, use **Restart to update** on the launcher (or quit VAATS). See [`docs/releases.md`](docs/releases.md).

Profile data lives at:

- Windows: `Documents\vaats\<profile>\`
- macOS: `~/Documents/vaats/<profile>/`

After updating AIRAC navdata (`nav/db.s3db`), copy back `callsigns.csv` if you removed it from the shared nav root.

## Controller documentation

Detailed guides for line controllers live in [`docs/`](docs/):

| File                                                                  | Purpose                                                           |
| --------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [`euroscope-transition-guide.md`](docs/euroscope-transition-guide.md) | Full EuroScope → VAATS guide (`home.html` ops UI)                 |
| [`quick-reference.md`](docs/quick-reference.md)                       | Cheat sheet — startup, strips, handoffs, F-keys                   |
| [`changelog.md`](docs/changelog.md)                                   | Doc and release notes for Discord or training channels            |
| [`releases.md`](docs/releases.md)                                     | Auto-update feed, EXCDS-Bridge packaging, CI token for maintainers |

**DSC** (`dsc.html`) is for facility builders only, not routine controlling.

## Development

### Prerequisites

- **Node.js** ≥ 20.19 (see [`.nvmrc`](.nvmrc); CI uses 22)
- **pnpm** 10.33.2 (`packageManager` in `package.json`)
- Native build tooling for optional deps (`canvas`, `bufferutil`, etc.) — `postinstall` runs `electron-rebuild` automatically

### Setup

```bash
pnpm install
```

Create a `.env` in the project root if you use the hosted sync server (optional for local work):

```env
VAATS_SERVER_URL=https://vaats-server.onrender.com
```

For local multi-controller sync without tokens, see `vaatsSync` and auth notes in [`docs/quick-reference.md`](docs/quick-reference.md#vaats-server-sync-multi-controller).

### Scripts

| Command                       | Description                                                              |
| ----------------------------- | ------------------------------------------------------------------------ |
| `pnpm dev`                    | Electron + Vite dev (`electron-vite dev`)                                |
| `pnpm build`                  | Production build to `out/`                                               |
| `pnpm pack`                   | Build + Windows NSIS installer under `dist/` (`--publish never`)         |
| `pnpm pack:publish`           | Build + publish installer to `vaats-releases` (needs `GH_TOKEN` / CI secret) |
| `pnpm test` / `pnpm test:run` | Vitest (watch / single run)                                              |
| `pnpm typecheck`              | TypeScript check                                                         |
| `pnpm lint`                   | ESLint                                                                   |

Optional: `VAATS_STANDALONE_REACT_DEVTOOLS=1 pnpm dev` with `pnpm devtools` in a second terminal for React DevTools on `home.html`.

### Project layout

| Path         | Role                                                              |
| ------------ | ----------------------------------------------------------------- |
| `main/`      | Electron main process, IPC, sockets, navdata                      |
| `preload/`   | Preload scripts                                                   |
| `renderer/`  | React UI — `launcher.html`, `home.html`, `dsc.html`               |
| `shared/`    | Types and code shared between main and renderer                   |
| `resources/` | Packaged assets for electron-builder                              |
| `docs/`      | Controller-facing markdown (source of truth for training/Discord) |

Bridge traffic uses **localhost:7501** (EXCDS-Bridge plugin → VAATS Socket.IO server).

### CI

On push/PR to `main`/`master`: `pnpm typecheck` and `pnpm test:run` (see [`.github/workflows/test.yml`](.github/workflows/test.yml)).

## Related projects

- **EXCDS-Bridge** — EuroScope plugin (DLL) that connects EuroScope to VAATS
- **vaats-server** — Optional Socket.IO backend for facility-wide strip/runway sync
- **vaats-releases** — Public GitHub Releases host for installers and `EXCDS-Bridge.zip`

## License

Copyright © 2026. All rights reserved unless otherwise noted in the repository.
