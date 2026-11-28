# Open Vitamix BLE

An open-source Web Bluetooth controller and protocol specification for Bluetooth-enabled **Vitamix Ascent and Venturist** blenders.

When Vitamix discontinued its official Perfect Blend companion app, owners lost the ability to create, store, and run custom multi-step blend programs over Bluetooth. This project documents the underlying BLE GATT transport and internal Modbus-style register protocol, providing a standalone browser-based controller with zero proprietary dependencies.

## Supported Hardware

| Panel Revision | Example Models | Bus Architecture | Status |
| :--- | :--- | :--- | :--- |
| **B-Panel (`PanelType 2`)** | Ascent A2500, A2300 | Front-panel bridge (`Slave 0x67`) | Verified working |
| **C-Panel (`PanelType 1`)** | Ascent A3500, Venturist V1200 | Direct multi-slave (`0x02`, `0x03`, `0x04`) | Implemented (needs field testing) |
| **Old B-Panel (`PanelType 3`)** | Early B-Panel firmware | Front-panel bridge (`Slave 0x67`, legacy registers) | Implemented (needs field testing) |

## Repository Layout

```text
open-vitamix-ble/
├── docs/
│   └── PROTOCOL.md        # Reverse-engineered BLE framing and Modbus register maps
├── prototype/
│   └── vitamix.html       # Working single-file Web Bluetooth controller
├── src/                   # Modular Progressive Web App (PWA) codebase (in progress)
├── tools/                 # Database and asset utilities
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start (Prototype)

Web Bluetooth requires a **secure context (HTTPS)** and a compatible browser (**Chrome / Edge** on Android, macOS, Windows, or Linux; **Bluefy** on iOS).

1. Host `prototype/vitamix.html` over HTTPS (for example via GitHub Pages or a local reverse proxy).
2. Open the page in a Web Bluetooth-capable browser and click **Connect to Vitamix**.
3. Select a built-in preset or build a custom 1-to-4 step RPM/duration/ramp curve, then click **Send Program**.
4. **A2500 / B-Panel note:** Turn the physical rotary dial out of Standby (`12 o'clock`) into the **Variable Speed (`1–10`)** zone to display the staged program timer, then press the physical **Start/Stop** toggle switch to run.

## Roadmap

- [x] Reverse-engineer BLE GATT characteristics, 5-byte bridge framing, and register maps across PanelTypes 1–3
- [x] Build single-file Web Bluetooth prototype (`prototype/vitamix.html`) with live polling and `localStorage` custom profiles
- [ ] Publish full register and state-machine documentation in `docs/PROTOCOL.md`
- [ ] Refactor into a modular offline-first PWA (`src/`) with embedded SQLite (`sql.js`)
- [ ] Add optional self-hosted sync server for multi-device recipe sharing across a local network

## Disclaimer

This is an independent, clean-room open-source project and is not affiliated with, endorsed by, or supported by Vita-Mix Corporation. Use at your own risk and always follow standard blender safety precautions (ensure the container and lid are properly seated before starting any blend).

## License

GPL 3.0
