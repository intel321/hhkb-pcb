# HHKB Keyboard PCB

A 60-key keyboard PCB with an HHKB-style layout. A Raspberry Pi Pico H plugs into two sockets on the board. It also has a volume knob (an encoder you press for mute) and a 4-pin plug for a small OLED screen.

This repo has only the KiCad schematic and PCB. The keyboard is part of a bigger e-ink writer deck; the firmware, the case and the rest of the deck aren't here.

| What | Version | Where |
|---|---|---|
| Schematic | Rev 3 | `HHKB_WRITER_DECK_KEYBOARD.kicad_sch`, plus one sheet per matrix row (`Matrix_r0` to `matrix_r7`) |
| PCB | Rev 3: 306 × 146 mm, 2 layers, 1.6 mm | `HHKB_WRITER_DECK_KEYBOARD.kicad_pcb` |
| Libraries | | `WriterDeck.pretty/` (footprints), `WriterDeck.3dshapes/` (3D models), `1_ECE_2300L_Components.kicad_sym` (symbols) |

Rev 3 passes KiCad's ERC and DRC with no errors (KiCad 10.0.6). It hasn't been built or tested yet.

![Rev 3 PCB, switch side](images/pcb-top.png)

## What you need

- KiCad 10. The design was drawn in 10.0.6. Install KiCad's standard libraries and 3D models too.
- To build one: the parts in step 2.

## 1. Open the project

1. Download or clone the whole repo. Keep the folders as they are.
2. Open `HHKB_WRITER_DECK_KEYBOARD.kicad_pro` in KiCad.
3. Open the schematic or the PCB from the project window.

The footprint and symbol tables use `${KIPRJMOD}`, so the project's own libraries load from this folder. Standard parts come from KiCad's built-in libraries.

## 2. Parts

| Ref | Qty | Part |
|---|---|---|
| | 1 | Raspberry Pi Pico H (RP2040) |
| J1, J2 | 2 | 1×20 female header, 2.54 mm |
| SW1–SW60 | 60 | MX-style switches, soldered |
| D1–D60, D65 | 61 | 1N4148, DO-35, 7.62 mm lead spacing |
| ENC1 | 1 | Alps Alpine EC12D1524403 encoder with push switch |
| R1, R4 | 2 | 0 Ω, 0805 |
| R2, R3, R5 | 3 | 2.2 kΩ, 0805 |
| R6, R7 | 2 (optional) | 4.7 kΩ, 0805, I2C pull-ups. Leave them off if the OLED has its own |
| J3 | 1 | JST PH 4-pin, side entry (S4B-PH-K) |
| ST1, ST2 | 2 | 2u Cherry-style PCB clip-in stabilizers (Enter, Left Shift) |
| ST3 | 1 | 7u Cherry-style PCB clip-in stabilizer (spacebar) |
| | 1 | 128×32 SSD1306 I2C OLED at 3.3 V (Waveshare 0.91 in) |

D1–D60 go on the bottom. D65 goes on top, next to the encoder. The band (cathode) goes to the square pad marked K.

## 3. Pinout

The matrix is 8 rows × 8 columns, scanned COL2ROW. The 60 keys and the encoder push use 61 of the 64 spots.

| Signal | Pico pin |
|---|---|
| ROW0–ROW7 | GP2–GP9 |
| COL0–COL7 | GP10–GP17 |
| Encoder A, B | GP21, GP22 |
| OLED SDA, SCL | GP0, GP1 |

The encoder push is ROW7/COL4, through D65. R5 adds a pull-up on COL4.

**OLED plug (J3):** 1 SCL, 2 SDA, 3 GND, 4 3.3 V. Check the cable by pin number, not wire colour. The OLED's I2C address is `0x3C`.

![Rev 3 PCB, underside](images/pcb-bottom.png)

## What's in this repo

| File or folder | Contents |
|---|---|
| `HHKB_WRITER_DECK_KEYBOARD.kicad_pro` | The KiCad project |
| `HHKB_WRITER_DECK_KEYBOARD.kicad_sch`, `Matrix_r0.kicad_sch` to `matrix_r7.kicad_sch` | Schematic: the main sheet and the eight matrix row sheets |
| `HHKB_WRITER_DECK_KEYBOARD.kicad_pcb` | The routed PCB |
| `WriterDeck.pretty/`, `fp-lib-table` | Project footprints. The `_Silk15` ones are KiCad footprints with wider silkscreen; their license is in the folder. The stabilizers are from [KiSwitch](https://github.com/kiswitch/kiswitch) (MIT) |
| `WriterDeck.3dshapes/` | KiSwitch stabilizer models (MIT, `LICENSE-MIT`) and a simple encoder fit block |
| `1_ECE_2300L_Components.kicad_sym`, `sym-lib-table` | Ground and resistor symbols from a course library |
| `images/` | PCB renders from KiCad |
