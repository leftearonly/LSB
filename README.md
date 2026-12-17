# Phantom Eclipse — Lightspeed & Pack Value Checker

Live URL: **https://leftearonly.github.io/LSB/**

A mobile-friendly **Star Wars: Galaxy of Heroes (SWGOH)** Lightspeed Bundle & pack value analyzer for **Phantom Eclipse**, themed for the **Era of Rogue One**.

## Features
- **1-Click Guild Member Lookup:** Pre-synced dropdown of all 50 Phantom Eclipse members (plus manual lookup by any 9-digit Ally Code or `swgoh.gg/p/...` URL).
- **Smart Upgrade Ranking:** Automatically separates bundles into **Best Upgrades For Your Roster** (`In Store` bundles ranked first, then `Coming Soon`, ordered lowest cost per upgrade first) and **Skip — Already At Target**.
- **Accurate Character & Ship Checks:** Matches units by canonical `base_id`, known aliases, and normalized unit name; evaluates characters by Relic tier and ships by Star (`★`) rarity.
- **Plain-English Roster Impact:** Displays unlocks, total Relic levels gained, star gains, and an inline preview of top upgraded units (with full unit breakdowns collapsed by default).
- **Regional Currency Auto-Detection:** Supports `USD`, `EUR`, `GBP`, `CAD`, `AUD`, `JPY`, `BRL`, `MXN`, `INR`, and `KRW` with regional App/Play Store price tiers.
- **Transparent Sync Schedule:** Displays the last changed/checked times and next scheduled check directly on the page in each visitor's local timezone.

---

## How Automatic Syncing Works (Zero Browser Rate Limits)

All heavy fetching runs inside **GitHub Actions** (`.github/workflows/sync-swgoh.yml`) and commits static JSON files into `data/`, which the page loads directly from GitHub Pages:

1. **Units & Bundle Definitions (`swgoh-utils/gamedata`):**
   - Pulls `units.json.br`, `Loc_ENG_US.txt.json.br`, `galacticBundle.json`, and `unitUpgrade.json` to keep all units, names, and bundle target Relic/Star tiers up to date.
2. **Guild Rosters (`swgoh-comlink`, every 30 minutes):**
   - Runs the official `ghcr.io/swgoh-utils/swgoh-comlink:latest` service container inside Actions to fetch all 50 guild members' current rosters directly from Capital Games' read-only endpoints.
   - Only rewrites `data/guild_rosters.json` when at least one member's stars, gear, or relic tiers actually change.
3. **Live Store Pricing (`swgoh.gg/packs/`, every 24 hours):**
   - Optionally routes a single daily check through `PACKS_PROXY_URL` (e.g., ZenRows) to pull live USD prices and `ACTIVE` / `UPCOMING` / `PERMANENT` status, falling back cleanly to `DEFAULT_STORE_CATALOG` and optional `data/active_store.json` overrides.

---

## Repository Structure

```text
├── .github/workflows/sync-swgoh.yml   # Automated 30-min sync workflow + Comlink service
├── scripts/sync_swgoh.py              # Sync script for gamedata, live store packs & Comlink rosters
├── data/
│   ├── units.json                     # Auto-synced unit catalog (characters & ships)
│   ├── packs.json                     # Auto-synced Lightspeed & Galactic bundles + pricing
│   └── guild_rosters.json             # Auto-synced Phantom Eclipse member rosters
├── index.html                         # Standalone single-page web app (GitHub Pages)
└── README.md
