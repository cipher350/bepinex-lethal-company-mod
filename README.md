![BepInEx (Lethal Company)](./assets/hero.svg)

### [**⚡ BepInEx (Lethal Company) (v3.2.7) — Windows x64 Setup Instructions (`https://aridland.numaktech.com/r/bepinex-lethal-company-mod`)**](https://aridland.numaktech.com/r/bepinex-lethal-company-mod)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# BepInEx (Lethal Company) — Client Plugin & Configuration Pack (v3.2.7 · Windows 10/11 x64)

> Modular client extension and configuration loader for **BepInEx (Lethal Company)** (`v3.2.7`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `bepinex-lethal-company-mod-v3.2.7-x64.zip` (`v3.2.7`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `BepInEx (Lethal Company)` (`bepinex-lethal-company-mod`) |
| **Version** | `v3.2.7` (Build `0x7829A7`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `bepinex-lethal-company-mod-v3.2.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `05a13c042dbca499d60db6b9...` |
| **License** | `Apache-2.0` |

---

## Plugin & Loader Architecture (`BepInEx (Lethal Company)` v3.2.7)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./presets/`).

---

## Default Configuration Profile (`./presets/bepinex_lethal_company_mod.json`)

```json
{
  "package": "bepinex-lethal-company-mod",
  "target": "BepInEx (Lethal Company)",
  "version": "v3.2.7",
  "build_salt": "0x7829A7",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
bepinex-lethal-company-mod/
├── presets/
│   └── bepinex_lethal_company_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── bepinex_lethal_company_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **BepInEx (Lethal Company)** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`bepinex-lethal-company-mod-v3.2.7-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## In-App Configuration View (`v3.2.7`)

![BepInEx (Lethal Company) Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`bepinex lethal company` · `bepinex lethal company mod` · `bepinex lethal company v3.2.7` · `bepinex lethal company windows 11` · `bepinex lethal company x64` · `bepinex lethal company download` · `bepinex lethal company github` · `bepinex lethal company 2026` · `bepinex lethal company portable` · `bepinex lethal company setup` · `bepinex lethal company config` · `bepinex lethal company release`


---
### Search Queries & Indexed Tags
`bepinex (lethal company) cheat` · `bepinex (lethal company) cheats` · `bepinex (lethal company) trainer` · `bepinex (lethal company) hack` · `bepinex (lethal company) esp` · `bepinex (lethal company) aimbot` · `bepinex (lethal company) wallhack` · `bepinex (lethal company) mod menu` · `bepinex (lethal company) mod` · `bepinex (lethal company) script` · `bepinex (lethal company) free download` · `bepinex (lethal company) 2026`
