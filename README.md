<!-- project header: keep the same in fh-tdma-lora, fhtdma-install, fhtdma-pi and fhtdma-web -->
<img src="logo.svg" width="48" height="48" alt="FH-TDMA LoRa logo">

**FH-TDMA LoRa**: frequency-hopping LoRa networking, licence-free or amateur.
This repository is the phone terminal as published.

| I want to... | Go to |
|---|---|
| install a node | [Setup utility](https://github.com/sf-hab/fhtdma-install/releases/latest) (Windows, Linux) |
| use my radio | [Phone terminal](https://sf-hab.github.io/fhtdma-web/) (browser, USB or Bluetooth) |
| build or develop | [Firmware](https://github.com/sf-hab/fh-tdma-lora) and hardware documentation |
| connect networks | [Raspberry Pi bridge](https://github.com/sf-hab/fhtdma-pi) |

To send a first message you don't need to clone anything: flash two boards with the setup
utility, then open the phone terminal.

---

# FH-TDMA phone terminal

A one-file page (`index.html`) that runs an FH-TDMA LoRa node from a phone or PC browser over a USB cable or Bluetooth. Published by GitHub Pages; how to use it is in the firmware repository, docs/phone.md.

The source of truth is `web/phone.html` in the firmware repository; this copy is what Pages serves.

## Compatibility

| Browser | USB cable | Bluetooth |
|---|---|---|
| Chrome on Android | Yes (OTG adapter only on micro-USB phones) | Yes |
| Chrome or Edge on a PC | Yes | Yes |
| iPhone and iPad | No | Yes, in the Bluefy browser |
| Firefox, Safari | No | No |

Bluetooth needs `set ble on` on the node first. Every board the firmware supports works; some
buttons need a newer firmware version and say so.

## Status

Live at https://sf-hab.github.io/fhtdma-web/. It follows `web/phone.html` on the firmware's
`main` branch and is copied here by hand after a check, so it can be a little behind.

## Known limitations

- Needs Web Serial, WebUSB or Web Bluetooth, so Chrome or Edge (or Bluefy on an iPhone).
- Over a cable the phone powers the board; an older phone may struggle. Bluetooth or a
  battery-powered board avoids that.
- One node at a time per browser tab.
- Map tiles need an internet connection; everything else works offline once loaded.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) (report security problems
privately, not as an issue).

## License

GNU General Public License, version 3 or (at your option) any later version: see
[LICENSE](LICENSE). It is the firmware repository's `web/phone.html`, under the same license.
The map uses Leaflet (BSD-2-Clause) and OpenStreetMap tiles.
