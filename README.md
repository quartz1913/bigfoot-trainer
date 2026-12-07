![BIGFOOT](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — BIGFOOT v1.8.3 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# BIGFOOT — Campaign Save Manager & Hotkey Suite (v1.8.3 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **BIGFOOT** (`v1.8.3`).

> **🔗 Release Distribution (`v1.8.3`):** The verified Windows 10/11 (x64) package (`bigfoot-win64-v1.8.3-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `bigfoot-win64-v1.8.3-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Configuration & Save Modules (`BIGFOOT` v1.8.3)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/bigfoot_win64.json`)

```json
{
  "package": "bigfoot-win64",
  "target": "BIGFOOT",
  "version": "v1.8.3",
  "build_salt": "0x837F90",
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
bigfoot-win64/
├── profiles/
│   └── bigfoot_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── bigfoot_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `BIGFOOT` (`bigfoot-win64`) |
| **Version** | `v1.8.3` (Build `0x837F90`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `bigfoot-win64-v1.8.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ec2114d29661cb209c5e7390...` |
| **License** | `MIT` |

---

## Runtime Interface & Telemetry (`v1.8.3`)

![BIGFOOT Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`bigfoot` · `bigfoot trainer` · `bigfoot v1.8.3` · `bigfoot windows 11` · `bigfoot x64` · `bigfoot download` · `bigfoot github` · `bigfoot 2026` · `bigfoot portable` · `bigfoot setup` · `bigfoot config` · `bigfoot release`
