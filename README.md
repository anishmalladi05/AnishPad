# AnishPad

A **5-key macropad** with a **push-button rotary encoder** and a **128 × 32 OLED screen**. It has **4 layers**, and the screen always shows what each key does on the current layer. The knob controls **volume** or **screen brightness** (press it to switch).

I made it because I wanted a macropad that was more customizable than my last one, which only had 4 buttons. That time the rotary encoder got the better of me, so this time I wanted to get one working, and I did!

Powered by a **Seeed Studio XIAO RP2040** running **CircuitPython**. Wired over USB-C. Made for macOS, but it's not hard to change for Windows.

---

## Features
- 5 MX switches + EC11 rotary encoder with push button
- 128 × 32 OLED that shows the current layer, what each key does, and the knob mode (`VOL` / `BRI`)
- 4 layers. **Single-tap** the layer key to go forward a layer, **double-tap** to go back one.
- Knob turns volume or brightness up/down. Press the knob to switch between them.

### Default layers
| Layer | Key 1 | Key 2 | Key 4 | Key 5 |
|-------|-------|-------|-------|-------|
| **N** | Undo | Redo | Spotlight | App switch (Cmd+Tab) |
| **M** | Undo | Redo | Save | Fullscreen |
| **S** | Close tab | New | First tab | Sidebar |
| **F** | Line | Dime | Save | Enter |

Key 3 is the layer key. Change any of these in `layer_data` in `code.py`.

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $4 |
| 2 | MX Cherry switches | 5 | [Amazon](https://www.amazon.com/dp/B0FYR9X5QH) | $15 |
| 3 | 128 × 32 I²C OLED (SSD1306, 5 V tolerant) | 1 | [Amazon](https://www.amazon.com/dp/B079BN2J8V) | $8 |
| 4 | EC11 push-button rotary encoder (bare, no breakout PCB) | 1 | [Amazon](https://www.amazon.com/dp/B0G528SYTB) | $8 |
| 5 | Keycaps (or 3D print them, files in `AnishPad CAD/`) | 5 | [Amazon](https://www.amazon.com/dp/B0CQ2Y15Y5) | $12 |
| 6 | Custom PCB (Gerbers in `PCB files/Gerber.ZIP`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| 7 | M3 × 16 mm socket head cap screws | 3 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| 8 | USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| | **Total (parts)** | | | **$66** |
| — | 3D printer + 1 spool of filament (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://us.store.bambulab.com/products/a1-mini) | $220 |
| — | Soldering iron + solder (tool) | 1 | — | — |

*The BOM is also in [`BOM.csv`](BOM.csv).*

---

## Wiring (pin map)
Everything is wired through the PCB. This is what the code expects:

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

---

## Files
```
AnishPad CAD/      → Fusion 360 (AnishPad Final.f3d), STEP + STL for case top/bottom, keycaps, key aligners
PCB files/         → KiCad schematic + PCB, Gerber.ZIP for ordering
CIRCUITPY FILES/   → code.py, boot.py, boot.txt, boot_out.txt
adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2 → CircuitPython firmware
```

---

## Assembly
1. **Order the PCB.** Upload `PCB files/Gerber.ZIP` to JLCPCB.
2. **Print** the case top, case bottom, keycaps and key aligners from `AnishPad CAD/`.
3. **Solder** the XIAO, 5 switches, rotary encoder and OLED onto the PCB.
4. **Put the PCB** into the bottom case.
5. **Place the top case** over it, and use the key aligners to line up the switches.
6. **Screw it together** with the 3 M3 screws.
7. **Press on the keycaps** and the encoder knob.

---

## Flashing
1. Put the XIAO in bootloader mode: hold **RESET**, double-press **BOOT**, then release **RESET**.
2. Plug it into your computer. A drive called **RPI-RP2** appears.
3. Drag the `.uf2` file onto it. It restarts as **CIRCUITPY**.
4. From the `CIRCUITPY FILES` folder in this repo:
   - Replace `code.py`
   - Replace `boot_out.txt`
   - Add `boot.txt`
   - Add `boot.py`
5. It should start working!

---

## Images
<img width="639" height="689" alt="AnishPad" src="https://github.com/user-attachments/assets/aa761919-fedf-4b37-bfdc-94b243a3d735" />
<img width="629" height="529" alt="AnishPad" src="https://github.com/user-attachments/assets/1335dcf0-91f7-4916-9b6c-c578b3d3bdb0" />
<img width="586" height="732" alt="AnishPad" src="https://github.com/user-attachments/assets/f88d5004-8b2f-4bc5-9d5d-bc84143cb687" />
<img width="675" height="729" alt="AnishPad" src="https://github.com/user-attachments/assets/fef40495-fbf9-4fce-986d-370623cca0c8" />
