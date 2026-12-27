# AnishPad

A 5-key macropad with a push-button rotary encoder and a 128 x 32 OLED. It has four layers, and the screen always shows what each key does on the current layer. The knob controls volume or screen brightness, and pressing it switches between the two.

My first macropad only had four keys, and I couldn't get the rotary encoder working on it. I built this one to be more customizable and to get the encoder right this time.

It runs CircuitPython on a Seeed Studio XIAO RP2040 and connects over USB-C. The shortcuts are set up for macOS but are easy to change for Windows.

![AnishPad exploded render with all electronics](images/AnishPad%20Render.webp)

*Render of the full CAD assembly: case, PCB, XIAO RP2040, switches, encoder, OLED and keycaps.*

## Features

- 5 MX switches and an EC11 rotary encoder with push button
- 128 x 32 OLED showing the current layer, each key's action and the knob mode (`VOL` or `BRI`)
- 4 layers: tap the layer key to go forward one layer, double-tap to go back one
- Knob adjusts volume or brightness; press it to switch modes

### Default layers

| Layer | Key 1 | Key 2 | Key 4 | Key 5 |
|-------|-------|-------|-------|-------|
| N | Undo | Redo | Spotlight | App switcher (Cmd+Tab) |
| M | Undo | Redo | Save | Fullscreen |
| S | Close tab | New | First tab | Sidebar |
| F | Line | Dime | Save | Enter |

Key 3 is the layer key. Everything is defined in `layer_data` in `code.py`.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $3.99 |
| MX switches | 5 | [Amazon](https://www.amazon.com/dp/B0FYR9X5QH) | $15 |
| 128 x 32 I2C OLED (SSD1306) | 1 | [Amazon](https://www.amazon.com/dp/B079BN2J8V) | $8 |
| EC11 push-button rotary encoder (bare, no breakout board) | 1 | [Amazon](https://www.amazon.com/dp/B0G528SYTB) | $8 |
| Keycaps (or print them from `AnishPad CAD/`) | 5 | [Amazon](https://www.amazon.com/dp/B0CQ2Y15Y5) | $12 |
| Custom PCB (Gerbers in `PCB files/Gerber.ZIP`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| M3 x 16 mm socket head cap screws | 3 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| **Total** | | | **$66** |

Tools used: Bambu Lab A1 mini with one spool of filament ([link](https://us.store.bambulab.com/products/a1-mini), $220) and a soldering iron. The BOM is also in [`BOM.csv`](BOM.csv).

## Pin map

All wiring is on the PCB. This is what `code.py` expects:

| XIAO pin | Connects to |
|----------|-------------|
| D0 | Switch 1 |
| D1 | Switch 2 |
| D2 | Switch 3 (layer key) |
| D3 | Switch 4 |
| TX (D6) | Switch 5 |
| RX (D7) | Encoder push button |
| D8 | Encoder A |
| D9 | Encoder B |
| SDA (D4) / SCL (D5) | OLED SDA / SCL |
| GND | Switch, encoder and OLED ground |

## CAD

- `AnishPad CAD/AnishPad Final.f3d` - full Fusion 360 assembly with all of the electronics: case, PCB, XIAO RP2040, switches, EC11 encoder, OLED, screws and keycaps
- `AnishPad CAD/AnishPad Electronics.step` - STEP of the populated PCB, exported from KiCad: XIAO RP2040, five MX switches, EC11 encoder and OLED
- `AnishPad CAD/*.step`, `*.stl` - case top, case bottom, keycap and key aligners

Full assembly in Fusion 360, with the PCB, XIAO, OLED, switches and encoder in place:

<img width="500" alt="AnishPad full CAD assembly" src="https://cdn.hackclub.com/019fee10-8f70-7ca9-990a-fc1dfe614bdf/Screenshot%202026-08-10%20at%204.22.45%E2%80%AFPM.png" />

## PCB

Schematic:

<img width="650" alt="AnishPad schematic" src="https://cdn.hackclub.com/019fa1a3-06f6-7267-b0e8-58c519827cb8/Screenshot%202026-07-26%20at%208.33.11%E2%80%AFPM.png" />

Routing:

<img width="500" alt="AnishPad PCB routing" src="https://cdn.hackclub.com/019fa1a3-12af-76bd-ab29-1d97d6229dd2/Screenshot%202026-07-26%20at%208.32.45%E2%80%AFPM.png" />

## Files

- `PCB files/` - KiCad schematic and PCB, plus `Gerber.ZIP` for ordering
- `CIRCUITPY FILES/` - `code.py`, `boot.py`, `boot.txt`, `boot_out.txt`
- `adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2` - CircuitPython firmware

## Assembly

1. Order the PCB by uploading `PCB files/Gerber.ZIP` to JLCPCB.
2. Print the case top, case bottom, keycaps and key aligners.
3. Solder the XIAO, switches, rotary encoder and OLED to the PCB.
4. Set the PCB in the bottom case and place the top case over it, using the key aligners to line up the switches.
5. Fasten the case with the three M3 screws.
6. Press on the keycaps and the encoder knob.

## Flashing

1. Enter bootloader mode: hold RESET, double-press BOOT, then release RESET.
2. Plug in the XIAO. A drive called RPI-RP2 appears.
3. Drag the `.uf2` file onto it. It restarts as CIRCUITPY.
4. From `CIRCUITPY FILES`, replace `code.py` and `boot_out.txt`, then add `boot.txt` and `boot.py`.

## Images
<img width="639" height="689" alt="AnishPad" src="https://github.com/user-attachments/assets/aa761919-fedf-4b37-bfdc-94b243a3d735" />
<img width="629" height="529" alt="AnishPad" src="https://github.com/user-attachments/assets/1335dcf0-91f7-4916-9b6c-c578b3d3bdb0" />
<img width="586" height="732" alt="AnishPad" src="https://github.com/user-attachments/assets/f88d5004-8b2f-4bc5-9d5d-bc84143cb687" />
<img width="675" height="729" alt="AnishPad" src="https://github.com/user-attachments/assets/fef40495-fbf9-4fce-986d-370623cca0c8" />
