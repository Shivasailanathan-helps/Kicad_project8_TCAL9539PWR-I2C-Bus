# Kicad_project8_TCAL9539PWR-I2C-Bus
2-layer KiCad 10 Qwiic (3.3V) breakout for TI TCAL9539PWR (TSSOP-24): 1.08-3.6V 16-bit I2C/SMBus I/O expander up to 1 MHz Fast-mode Plus. Features Agile I/O (drive strength, pull-up/down, latchable inputs, open-drain/push-pull), maskable INT, RESET, 0x74-0x77 addresses, solder jumpers &amp; test points.
# TCAL9539PWR — 16-Bit I2C I/O Expander Breakout (Week 8)

![KiCad](https://img.shields.io/badge/KiCad-10-blue)
![Layers](https://img.shields.io/badge/PCB-2--Layer%20FR--4-0047AB)
![DRC](https://img.shields.io/badge/DRC-0%20Errors%20%7C%200%20Unconnected%20%7C%200%20Parity-brightgreen)

A compact, production-ready **2-layer Qwiic-compatible breakout board** for the **Texas Instruments `TCAL9539PWR`** (`TSSOP-24`) 16-bit I2C I/O expander, designed in **KiCad 10** with DFM-compliant NSMD pads, symmetric GPIO fanouts, configurable solder jumpers, dedicated bench-debug test points, and full `GND` stitching.

Part of the open-source hardware engineering series alongside [Project 03 — Regulated Power Supply](https://github.com/Shivasailanathan-helps), [Project 04 — 555 On-Delay Timer](https://github.com/Shivasailanathan-helps), and [Project 05 — ATtiny85 USB Module](https://github.com/Shivasailanathan-helps).

---

## Visual Preview


[3D Front]<img width="959" height="487" alt="image" src="https://github.com/user-attachments/assets/b5e78df4-14da-460a-8c7e-3e0fd856d324" />
[3D Back]<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/d5712b14-a7f5-4677-8b07-1bbd1a0e7e2f" />
[PCB Layout] <img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/d181619f-94b4-4091-ae28-66cb77fe448a" />

---

## Hardware Specifications & Board Metrics

| Parameter | Specification |
| :--- | :--- |
| **Core IC** | TI `TCAL9539PWR` (`TSSOP-24`, `0.65 mm` pitch) |
| **Operating Rail** | `+3.3 V` DC (Qwiic ecosystem compatible) |
| **PCB Stackup** | 2-layer, `1.6 mm` FR-4, **Blue** solder mask, **White** silkscreen |
| **Board Outline** | `[XX.X mm × XX.X mm]` *(update from `Edge.Cuts`)*, rounded corners |
| **Mounting Holes** | `4 × M3` (`3.2 mm` drill, `_Pad` gold-plated, tied to `GND`)* |
| **Net Classes** | `Power` (`0.50 mm` for `+3.3V` / `GND`), `Default` (`0.20–0.25 mm` signals) |
| **Board Complexity** | `98` pads · `38` vias · `248` track segments · `27` nets |
| **Final DRC Status** | **`0` Errors · `0` Unconnected · `0` Schematic Parity** (`8` minor silkscreen-clipping warnings, `5` ignored tests) |

*\*Note: `H5`–`H8` are tied to `GND` on this revision; use nylon M3 standoffs if full chassis isolation is required.*

---

## Pinout Mapping



### Qwiic Connectors (`J1`, `J2` — `JST SH` 4-Pin, `1.00 mm` Pitch, Daisy-Chainable)
| Pin | Signal | Description |
| :---: | :--- | :--- |
| `1` | `GND` | Ground reference |
| `2` | `+3.3V` | Regulated `+3.3 V` power rail |
| `3` | `SDA` | I2C serial data (open-drain) |
| `4` | `SCL` | I2C serial clock (open-drain) |

### Port Headers (`J3`, `J4` — `1×10`, `2.54 mm` Pitch Vertical)
| Header | Pins (1 → 10) |
| :---: | :--- |
| **`J3` (Port 0)** | `3V3`, `P00`, `P01`, `P02`, `P03`, `P04`, `P05`, `P06`, `P07`, `GND` |
| **`J4` (Port 1)** | `3V3`, `P17`, `P16`, `P15`, `P14`, `P13`, `P12`, `P11`, `P10`, `GND` |

### Control & Bus Header (`J5` — `2×3`, `2.54 mm` Pitch Vertical)
| Pin | Signal | Pin | Signal |
| :---: | :--- | :---: | :--- |
| `1` | `/SDA` | `2` | `/~{RESET}` |
| `3` | `/SCL` | `4` | `/A0` |
| `5` | `/~{INT}` | `6` | `/A1` |

### Onboard Test Points (`TP1`–`TP5`, Bare Copper `1.5 mm` SMD Pads — Excluded from BOM/POS)
| Ref | Net | Measurement Purpose |
| :---: | :--- | :--- |
| **`TP1`** | `+3.3V` | Rail continuity, brownout/voltage-drop check, and AC-coupled ripple check |
| **`TP2`** | `GND` | Dedicated multimeter / oscilloscope reference ground |
| **`TP3`** | `/SDA` | I2C data waveform probing without touching fine-pitch Qwiic/`U1` pins |
| **`TP4`** | `/SCL` | I2C clock integrity and rise-time verification |
| **`TP5`** | `/~{INT}` | Oscilloscope trigger point for open-drain interrupt pulses |

---

## I2C Configuration & Solder Jumpers

### Address Selection (`SJ2` = `A0`, `SJ3` = `A1`)
Both `A0` and `A1` are pulled low to `GND` via `4.7 kΩ` resistors (`R5`, `R6`) by default. Bridging `SJ2` or `SJ3` with solder pulls the respective address pin high to `+3.3V`:

| `SJ3` (`A1`) | `SJ2` (`A0`) | 7-Bit I2C Address | Notes |
| :---: | :---: | :---: | :--- |
| Open (`0`) | Open (`0`) | **`0x74`** | **Default** |
| Open (`0`) | Closed (`1`) | `0x75` | — |
| Closed (`1`) | Open (`0`) | `0x76` | — |
| Closed (`1`) | Closed (`1`) | `0x77` | — |

### Bus Pull-Up Jumper (`SJ1` — 3-Pole Open)
* Leave **`SJ1` bridged** when this board is the sole source of I2C pull-ups on the bus.
* Leave **`SJ1` open** when daisy-chaining multiple Qwiic modules that already carry onboard pull-up resistors, preventing combined parallel pull-up resistance from dropping too low.

---

## Circuit Design & First-Principles Notes

### Open-Drain Architecture & RC Transient Dynamics
The I2C bus (`SDA`, `SCL`) and interrupt output (`~{INT}`) are **open-drain**: devices can only pull the line **low** to `GND` and rely on external pull-up resistors ($R_p$) to charge total bus and stray trace capacitance ($C_b$) back toward $V_{CC}$ (`+3.3V`).

The rising edge follows an exponential RC charging curve:

$$V(t) = V_{CC}\left(1 - e^{-\frac{t}{R_p C_b}}\right)$$

Using the standard I2C 30%-to-70% rise-time thresholds:

$$t_r = R_p C_b \ln\!\left(\frac{0.7}{0.3}\right) \approx 0.8473 \, R_p C_b$$

* **Why `4.7 kΩ` (`R1`–`R4`) is chosen:** At `+3.3V`, static sink current during a logic LOW is modest:

  $$I_{OL} \approx \frac{3.3\text{ V}}{4.7\text{ k}\Omega} \approx 0.70\text{ mA}$$

  This balances clean rise times across short breakout traces against low power dissipation and driver stress. On multi-board Qwiic chains, opening `SJ1` avoids excessive combined sink current.
* **Test-point stub discipline:** `TP3`–`TP5` are tapped close to existing `SDA`, `SCL`, and `~{INT}` tracks to keep added stub capacitance negligible and avoid edge ringing.

### Power Integrity & Decoupling
* Bulk (`C1`, `10 µF`) and high-frequency bypass (`C2`, `100 nF`) capacitors sit directly beside `U1`'s power entry so transient switching currents loop tightly back to `GND` rather than crossing the board.
* Both copper layers carry filled `GND` pours stitched together with **`38` vias** across capacitor returns, connector entries, board corners, and open copper islands to keep return-current paths short and low-inductance.

---

## Package DFM & PCB Layout Strategy

* **NSMD Pads on Fine-Pitch SMT:** Non-solder-mask-defined pads on `U1` (`TSSOP-24`, `0.65 mm` pitch) and `J1`/`J2` (`JST SH`, `1.00 mm` pitch) give reliable fillet wetting and consistent solder-mask expansion during assembly.
* **Hand-Solder-Friendly Passives:** `C1` (`0603`), `C2` (`0402`), and `D1` (`0603`) use KiCad's extended `_HandSolder` pad variants for easier bench rework.
* **Safe Test & Probe Separation:** `TP1` (`+3.3V`) and `TP2` (`GND`) sit on opposite corners of the board so a slipping probe tip cannot short the power rail directly to ground.
* **Board Portability:** Local symbols, `.pretty` footprints, and 3D models live under `hardware/libs/` with project-relative `sym-lib-table` and `fp-lib-table` entries so anyone cloning the repo opens the board cleanly without missing-library warnings.

### `PW0024A` Datasheet References (`TSSOP-24`, `1.2 mm` max height)

| Package Outline | Land Pattern & NSMD Mask Details | Stencil Design (`0.125 mm` thick) |
| :---: | :---: | :---: |
| ![PW0024A Package Outline](images/datasheet/pw0024a-package-outline.png) | ![PW0024A Land Pattern NSMD](images/datasheet/pw0024a-land-pattern-nsmd.png) | ![PW0024A Stencil Design](images/datasheet/pw0024a-stencil-design.png) |

*Source: Texas Instruments `TCAL9539` datasheet (`SCPS241`), Section 11.2 Mechanical Data (`PW0024A`).*

*Figures adapted from the Texas Instruments `TCAL9539` datasheet (`SCPS241`).*

<img width="427" height="390" alt="image" src="https://github.com/user-attachments/assets/1dc91685-2763-4125-89ef-499979e05c92" />
<img width="600" height="616" alt="image" src="https://github.com/user-attachments/assets/4af00fc0-6ec0-4953-856d-18e4b8f1ddc2" />
<img width="594" height="625" alt="image" src="https://github.com/user-attachments/assets/46a4b1f6-bb07-4f52-8ec5-1f1beea63530" />
<img width="589" height="655" alt="image" src="https://github.com/user-attachments/assets/477d340a-17d9-4e7a-8089-1cf06160f2fe" />

### IC Reference: Simplified Diagram & Package Pinout

| Simplified Block Diagram | `TSSOP-24` (`PW`) Pinout — Top View |
| :---: | :---: |
| ![TCAL9539 Simplified Schematic](images/datasheet/tcal9539-simplified-schematic.png) | ![TCAL9539 TSSOP-24 Pinout](images/datasheet/tcal9539-pw24-pinout.png) |

*Figures adapted from the Texas Instruments `TCAL9539` datasheet (`SCPS241`).*

<img width="414" height="279" alt="image" src="https://github.com/user-attachments/assets/6be7ce2d-e629-43a1-82ce-2952800a5511" />

---

## Bill of Materials (BOM)

*Total entries: `28` designators (`23` populated/mechanical parts + `5` bare-copper test points excluded from BOM/CPL).*

| Ref | Qty | Value / Part | KiCad Footprint | Notes |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | `TCAL9539PWR` | `Package_SO:TSSOP-24_4.4x7.8mm_P0.65mm` | 16-bit I2C I/O expander |
| `C1` | 1 | `10u` | `Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder` | Bulk decoupling cap |
| `C2` | 1 | `100n` | `Capacitor_SMD:C_0402_1005Metric_Pad0.74x0.62mm_HandSolder` | Bypass decoupling cap |
| `D1` | 1 | `LED - G` | `LED_SMD:LED_0603_1608Metric_Pad1.05x0.95mm_HandSolder` | Power indicator LED |
| `R1`–`R4` | 4 | `4K7` | `Resistor_SMD:R_0402_1005Metric` | Pull-up resistors (`SDA`/`SCL`/control)* |
| `R5`–`R6` | 2 | `4K7` | `Resistor_SMD:R_0402_1005Metric` | Pull-down resistors (`A0`, `A1`) |
| `R7` | 1 | `1K` | `Resistor_SMD:R_0402_1005Metric` | Series resistor for `D1` |
| `J1`–`J2` | 2 | `QWIIC` (`SM04B-SRSS-TB`) | `JST_SH:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` | I2C Qwiic ports |
| `J3`–`J4` | 2 | `Conn_01x10_Pin` | `Connector_PinHeader_2.54mm:PinHeader_1x10_P2.54mm_Vertical` | Port 0 & Port 1 GPIO headers |
| `J5` | 1 | `Pin 2x3` | `Connector_PinHeader_2.54mm:PinHeader_2x03_P2.54mm_Vertical` | `SDA`/`SCL`/`~{INT}`/`~{RESET}`/`A0`/`A1` |
| `SJ1` | 1 | `SolderJumper_3_Open` | `Jumper:SolderJumper-3_P1.3mm_Open_Pad1.0x1.5mm_*` | I2C pull-up jumper *(verify suffix)* |
| `SJ2`–`SJ3` | 2 | `SolderJumper_2_Open` | `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm*` | `A0` / `A1` address jumpers *(verify suffix)* |
| `H5`–`H8` | 4 | `MountingHole_Pad` | `MountingHole:MountingHole_3.2mm_M3_Pad` | PCB feature (no part to purchase) |
| `TP1`–`TP5` | 5 | `TestPoint` | `TestPoint:TestPoint_Pad_D1.5mm` | **DNP / Excluded from BOM & POS** |

*\*Confirm exact `R1`–`R4` individual net assignments from `docs/TCAL9539PWR_Schematic.pdf`.*

---

## Design & Verification Log

- [x] Created custom `TCAL9539PWR` symbol and verified `TSSOP-24` / `JST SH` footprints for DFM compliance.
- [x] Defined `Power` (`0.50 mm`) and `Default` (`0.20–0.25 mm`) net classes; routed symmetric `P00`–`P07` and `P10`–`P17` fanouts.
- [x] Placed `C1` (`10 µF`) and `C2` (`100 nF`) decoupling caps beside `U1` with tight return paths.
- [x] Added `5` dedicated test points (`TP1`–`TP5`) using `Connector:TestPoint` symbols excluded from BOM/POS.
- [x] Placed `GND` stitching vias (`38` total vias across both pours).
- [x] Cleared all `10` initial clearance violations (including `/A1`–`GND` via and `/A0`–`+3.3V` pinches) and resolved the `C2` Pad `2` thermal-relief spoke violation.
- [x] Resolved all `6` schematic-to-PCB parity mismatches on `TP1`–`TP5` (wired floating schematic pins and re-linked `TP2` by reference designator).
- [x] Final DRC with **Refill all zones** + **Test for parity between PCB and schematic** enabled: **`0` Errors · `0` Unconnected Items · `0` Schematic Parity**.
- [ ] Verify physical prototype bring-up (rail continuity, `3.3 V` test at `TP1`, `i2cdetect` at `0x74`–`0x77`).

---

## Manufacturing & Export Settings

When submitting `production/gerbers/*.zip` to a PCB fab (JLCPCB, PCBWay, LionCircuits, etc.):
* **Layers:** `2`
* **Thickness:** `1.6 mm` FR-4
* **Solder Mask Colour:** **Blue** *(select explicitly at checkout)*
* **Silkscreen:** White
* **Surface Finish:** HASL (or ENIG for flatter fine-pitch `TSSOP-24` / Qwiic pads)
* **Copper Weight:** `1 oz`

---

## Extras: Key Design Rationale

### Why External Pull-Ups (`R1`–`R4` = `4.7 kΩ`) and a 3-Pole Solder Jumper (`SJ1`)?

- **Open-Drain Bus Architecture:** `SDA`, `SCL`, and `~{INT}` are open-drain lines that can only pull low to `GND` and need external pull-up resistors to return high to `VCC`, while `~{RESET}` also requires a pull-up to `VCC` when not actively driven. Per the TI `TCAL9539` datasheet (SCPS241), the pull-up resistance limits are:

$$R_{p(\min)} = \frac{V_{CC} - V_{OL(\max)}}{I_{OL}}, \qquad R_{p(\max)} = \frac{t_r}{0.8473 \times C_b}$$

  This covers Standard-mode (`100 kHz`, `400 pF` max), Fast-mode (`400 kHz`, `400 pF` max), and Fast-mode Plus (`1 MHz`, `550 pF` max, `120 ns` max rise time). At `3.3 V` with `4.7 kΩ`, low-level sink current is roughly `(3.3 V - 0.4 V) / 4.7 kΩ ≈ 0.62 mA`, staying well within the datasheet minimums (`20 mA` on `SDA` and `4 mA` on `~{INT}` at `V_OL = 0.4 V`). *(Note: the chip's programmable `100 kΩ` typical internal pull-up/pull-down resistors apply only to the `P00`–`P17` Agile I/O ports, not to the I2C bus.)*
- **Daisy-Chaining Protection (`SJ1`):** On a daisy-chained Qwiic bus, pull-up resistors from multiple boards sit in parallel, lowering effective resistance and increasing sink current. Keeping `SJ1` as an open 3-pole jumper lets you bridge it when this board stands alone and leave it open when another module already provides pull-ups.

### Why `4.7 kΩ` Pull-Downs (`R5`, `R6`) and 2-Pole Address Jumpers (`SJ2`, `SJ3`)?

- **Conflict-Free Multi-Device Addressing:** `A0` and `A1` must be tied to `VCC` or `GND` rather than left floating. Defaulting both low through `4.7 kΩ` pull-downs (`R5`, `R6`) sets the default 7-bit address to `0x74`, while bridging `SJ2` (`A0`) and/or `SJ3` (`A1`) to `+3.3V` selects `0x75`, `0x76`, or `0x77`—supporting up to four `TCAL9539PWR` boards on the same bus.

### Why Dual Decoupling Capacitors (`C1`, `C2`), `GND` Stitching Vias, and NSMD Pads?

- **Power Integrity:** Following TI's layout guidelines, a bulk capacitor (`C1` = `10 µF`) paired with a high-frequency bypass capacitor (`C2` = `100 nF`) sits right beside `U1` Pin `24` (`VCC`) to buffer brief supply glitches and filter fast switching ripple. Stitching the `F.Cu` and `B.Cu` `GND` copper pours with `38` total vias provides short, low-inductance return paths.
- **DFM & Hand-Assembly:** TI's `PW0024A` (`TSSOP-24`, `0.65 mm` pitch) land pattern recommends **Non-Solder Mask Defined (NSMD)** pads for reliable fillet wetting. Extended `_HandSolder` pad variants on `C1` (`0603`), `C2` (`0402`), and `D1` (`0603`) make bench soldering and rework much easier.

---

## Design Problems Encountered & Practical Rectifications

During the design, routing, and verification of the TI `TCAL9539PWR` (`1.08–3.6 V`, `TSSOP-24`) 16-bit I2C I/O expander breakout in KiCad 10, the following issues were identified and resolved:

### 1. Test Point Footprint & Symbol Selection Confusion

- **Problem:** Searching `testpoint` in the Footprint Chooser surfaced bulky 1-hole, 2-hole, and branded entries (`TestPoint_2Pad_...`, `TestPoint_Bridge_...`, `TestPoint_Keystone_5000-5004_Miniature`), while the Symbol Chooser listed `TestPoint_2Pole`, `CoaxialSwitch_Testpoint`, and multiple shape variants.
- **Theory:** 2-pad, wire-loop bridge, and Keystone footprints waste board space or add unnecessary BOM cost and will not match a 1-pin test-point symbol. A flat, bare exposed SMD copper pad gives zero-cost probe access.
- **Rectification:** Standardised all five test points (`TP1`–`TP5`) on the single-pin `Connector:TestPoint` symbol with `TestPoint:TestPoint_Pad_D1.5mm` footprints, keeping them excluded from BOM/position exports while remaining on the PCB.

### 2. `TP1` Placement Near the Grounded Mounting Hole

- **Problem:** `TP1` (`+3.3V`) sat close to the mounting hole adjacent to `J4` Pin `1` (`GND`) and the `D1`/`R7` area.
- **Theory:** Standard M2.5/M3 metal screw heads and washers overhang beyond the plated ring. Placing an exposed `+3.3V` test pad right beside a `GND`-connected mounting hole risks accidental rail-to-ground shorts during assembly or probing.
- **Rectification:** Positioned `TP1` in the open pocket beside `J4` Pin `1` (`+3.3V`) with breathing room from `D1`, `R7`, and the mounting-hole ring, and verified clearance in both 2D and 3D views.

### 3. Interactive Router Deflecting `+3.3V` Track Around Unassigned `TP1`

- **Problem:** Routing `+3.3V` into `TP1` deflected the track around the pad with a `0.2000 mm` grey clearance halo; `TP1` Pad `1` displayed only `1` (no net), whereas `J4` Pin `1` showed `+3.3V`, because test points had not been added in the Schematic Editor yet.
- **Theory:** KiCad's Interactive Router blocks shorting a live net (`+3.3V`) onto an unassigned pad or a mismatched net name (e.g. `3.3V` without `+`). Schematic-driven workflows require test points to inherit their nets from the schematic so `F8` syncs preserve them.
- **Rectification:** Added `TP1`–`TP5` in the Schematic Editor, saved, ran `F8` (**Update PCB from Schematic**) with reference re-linking enabled so `TP1` inherited `+3.3V` in place, and routed `TP1` straight into the `+3.3V` rail on `F.Cu`.

### 4. Decoupling Capacitors & `GND` Stitching Vias: Schematic vs. PCB

- **Problem:** Uncertainty over whether `GND` stitching vias required schematic symbols/library searches and how to search for a decoupling capacitor in KiCad.
- **Theory:** Stitching vias are purely copper layer transitions tying existing `F.Cu` and `B.Cu` `GND` pours together—they do not belong in the schematic and persist across `F8` syncs. "Decoupling" describes how a standard non-polarised capacitor (`Device:C`) is wired between `+3.3V` and `GND` near `U1` Pin `24`, rather than a special library part.
- **Rectification:** Confirmed `C1` (`10 µF`) and `C2` (`100 nF`) were already placed next to `U1`, and placed `GND` stitching vias directly using **Add a via** in the PCB Editor (assigned to `GND` and duplicated across open copper areas, bringing the board to `38` total vias), then refilled pours (`B`).

### 5. Track-to-Via & Trace Clearance Violations (`10` DRC Errors)

- **Problem:** DRC flagged `10` spacing errors (`0` unconnected items), including a `0.1100 mm` gap between the `GND` via on `R6` Pad `2` and the horizontal `/A1` trace (`2.9000 mm`) on `F.Cu`, plus `0.1500 mm` gaps between `/A0` and `+3.3V` on `B.Cu`, against a `0.2000 mm` minimum clearance rule (and a `0.1846 mm` violation further down the list).
- **Theory:** Clearances below `0.2000 mm` increase etch-bridging and short-circuit risk during fabrication. Nudging the signal track away is safer than pushing a `GND` via right up to an SMD pad, which can wick solder away during reflow.
- **Rectification:** Switched to a fine grid (`0.1000 mm` / `0.0500 mm`), used **Drag (`D`)** to nudge the `/A1` segment downward (keeping angled ends attached) and opened spacing along `/A0` and `+3.3V` on `B.Cu`, clearing all `10` clearance errors.

### 6. Stale `(Deleted Item)` Entries After Editing Tracks

- **Problem:** After adjusting flagged traces, the DRC window continued showing `Errors (10)` with `(Deleted Item)` rows instead of clearing fixed items.
- **Theory:** KiCad's DRC dialog freezes the previous run rather than re-checking live during edits. Dragging or rerouting replaces internal object IDs, turning older markers into orphaned `(Deleted Item)` entries.
- **Rectification:** Clicked **Delete All Markers** and re-ran **Run DRC** (with **Refill all zones before performing DRC** ticked) to generate a live report confirming fixed items cleared.

### 7. Thermal Relief Spoke Count DRC Violation (`C2` Pad `2`)

- **Problem:** One final DRC error remained: `Thermal relief connection to zone inc... F.Cu; zone min spoke count 2; actual 1` on `Pad 2 [GND]` of `C2`.
- **Theory:** Heavy copper pours wick iron heat rapidly during soldering, so thermal relief spokes prevent cold solder joints. The diagonal `P17` trace passing above-right of `C2` pinched off the `F.Cu` `GND` pour, leaving space for only `1` spoke on the left (KiCad ignores manual `GND` stubs when counting zone spokes).
- **Rectification:** Opened the zone connection bottleneck at `C2` Pad `2` and refilled both copper pours (`B`), bringing DRC to **`0` Errors** and **`0` Unconnected Items**.

### 8. Schematic Parity Mismatches (`6` Warnings) & `TP3`–`TP5` Net Check

- **Problem:** Enabling **Test for parity between PCB and schematic** flagged `6` warnings even though all five `TestPoint_Pad_D1.5mm` footprints were assigned: `TP1`, `TP3`, `TP4`, and `TP5` had floating, unconnected pins in the schematic (`unconnected-(TPx-Pad1)`) vs. live PCB nets (`+3.3V`, `/SDA`, `/SCL`, `/~{INT}`), while `TP2` reported `Missing footprint TP2 (TestPoint)` and `Extra footprint TP2 GND`. In addition, the visible front silkscreen (`TP3 INT`, `TP4 SDA`, `TP5 SCL`) differed from DRC's pad nets (`/SDA`, `/SCL`, `/~{INT}`), and `H5`–`H8` remained tied to `GND` in the schematic.
- **Theory:** Unwired schematic pins receive auto-generated `unconnected-` nets that clash with routed PCB pads during parity checking, and appending extra text (`GND`) inside a Reference field breaks reference-based symbol linking.
- **Rectification:** Wired `TP1`–`TP5` to their matching nets in the Schematic Editor, cleaned `TP2`'s exact Reference string, and synced via `F8` with reference re-linking—reaching **`Violations (0)`**, **`Unconnected Items (0)`**, and **`Schematic Parity (0)`** across `98` pads, `38` vias, `248` track segments, and `27` nets. *(Final visual check flagged for `TP1`–`TP3` visibility and `TP3`–`TP5` silkscreen-to-net matching in 3D Viewer before export.)*

### 9. Silkscreen Clipped by Solder Mask (`TCAL9539PWR` Across `J5`) & Label Polish

- **Problem:** `Warnings` flagged `Silkscreen clipped by solder mask` where the `B.Silkscreen` text `TCAL9539PWR` ran across `J5`'s through-hole pads (`1`–`4`, etc.), and early front test-point labels mixed naming conventions (`TP1(3.3V)`, `TP2(GND)`, `INT TP`, `SDA TP`, `SCL TP`).
- **Theory:** Fab houses automatically clip silkscreen ink over solder-mask openings and drills to prevent pad contamination, leaving broken or illegible text.
- **Rectification:** Standardised front test-point labels (`TP1 3.3V`, `TP2 GND`, `TP3 INT`, `TP4 SDA`, `TP5 SCL`) and noted `TCAL9539PWR` on `B.Silkscreen` (still overlapping `J5` with `8` remaining hidden warnings in the final screenshot, plus an unsaved `*TCAL 9539` buffer) for a quick move onto clean blue mask behind `U1` and `Ctrl+S` save prior to Gerber export.

----  

## Extras

### Why `SCL` Can Be Bi-Directional (Clock Stretching & Multi-Master)

In the I2C protocol, `SCL` can be bi-directional for two reasons: **clock stretching** and **multi-master arbitration**. Microcontroller-based targets sometimes hold `SCL` low to buy time to process bytes, and masters that fail to handle clock stretching (or drive `SCL` push-pull high) break compatibility. Pure hardware-logic targets like the `TCAL9539PWR` normally treat `SCL` as an input clock line and do not stretch it—the open-drain pull-up resistor (`SJ1` / `R1`–`R4`) keeps the bus safe across mixed controllers.

<img width="1128" height="472" alt="image" src="https://github.com/user-attachments/assets/4cb3d0f8-48ee-4da3-9f64-d7e4deca9cde" />
<img width="1105" height="403" alt="image" src="https://github.com/user-attachments/assets/6e953b1e-a3f1-4666-a1f1-78ca1ec2f8f0" />

### Simulation Strategy (No Vendor SPICE Model)

Manufacturers rarely publish SPICE models for digital I2C I/O expanders because register/logic behaviour is already guaranteed by the datasheet. Instead, the critical analog edges can be checked in **KiCad (`ngspice`)**, **LTspice**, or **Falstad**:

- **I2C Pull-Up RC Rise Time:** Model the `4.7 kΩ` (or alternate `2.2 kΩ`) pull-up charging `30–50 pF` of PCB trace and jumper capacitance to ensure rising edges stay clean enough for your target bus speed (`100 kHz`, `400 kHz`, or `1 MHz` Fast-mode Plus).
- **GPIO Current Limiting:** Simulate driving an LED or transistor driver input from `P00`–`P17` to verify series resistance keeps per-pin current safely below the datasheet limits (`I_OH = -10 mA`, `I_OL = 25 mA`).

<img width="315" height="285" alt="image" src="https://github.com/user-attachments/assets/bf171846-eab9-4e03-85ea-2255ded14065" />


## License

Hardware design files and documentation are released under the **MIT License** (or **CERN-OHL-P v2** — update `LICENSE` to match your preference).

----

## References

- Texas Instruments, *TCAL9539 Low-Voltage 16-Bit I2C-Bus, SMBus I/O Expander Datasheet* (`SCPS241`).
- Note: Datasheet diagrams in `images/datasheet/` remain the property of Texas Instruments and are included solely for technical reference alongside this breakout design.
