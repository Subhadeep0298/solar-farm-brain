# Solar Farm Brain

A solar-powered irrigation controller for small farms. It reads soil moisture by LoRa radio, opens and closes two water valves, and keeps working without internet. A camera with on-device AI is planned as a second stage.

This is a college project, designed around a 1-acre field with two irrigation zones.

> **Status: Rev A, not yet built or tested.** The board passes KiCad's design rules check, but no physical board has been tested. Read [Known issues](#known-issues) before ordering or powering one.

![Main controller board, 3D view](hardware/main-controller/images/board-3d.png)

## Progress

| Part | Status |
| --- | --- |
| Main controller board, Rev A | Designed, not built |
| Probe node board | Not started |
| Heltec firmware | Not started |
| AI camera (Raspberry Pi 5 and AI HAT+) | Planned, Stage 2 |
| 3D-printed inner case | Designed, not printed |

## How it works

```mermaid
flowchart LR
  P["Soil probe nodes<br/>one per zone"] -- LoRa --> H["Heltec controller<br/>runs the watering rules"]
  H -- 12 V --> V["Valve 1 and Valve 2"]
  C["Crop camera<br/>Stage 2"] --> R["Raspberry Pi 5 + AI HAT+<br/>Stage 2"]
  H <-- USB --> R
  R -- 4G --> A["Phone alerts"]
  S["100 W solar panel<br/>12.8 V 42 Ah battery"] --> H
  S --> R
```

1. Each probe node reads the soil and sends the result by LoRa.
2. The Heltec compares the reading with that zone's crop setting.
3. It opens the valve when the soil is too dry and closes it at the stop limit.
4. The farmer can override either valve with a switch on the board.

The valves are normally closed, so they shut if power is lost.

## Files

| File | What it is |
| --- | --- |
| [`case-base.stl`](hardware/case/case-base.stl) | 3D-printable case, bottom half |
| [`case-lid.stl`](hardware/case/case-lid.stl) | 3D-printable case, lid |
| [`schematic.pdf`](hardware/main-controller/schematic.pdf) | Circuit diagram |
| [`gerbers.zip`](hardware/main-controller/gerbers.zip) | Manufacturing files for the board maker |
| [`parts-list.csv`](hardware/main-controller/parts-list.csv) | Parts list |
| [`parts-list.xlsx`](hardware/main-controller/parts-list.xlsx) | The same parts list for Excel |
| [`design-rules-check.json`](hardware/main-controller/design-rules-check.json) | KiCad 10.0.8 report: 0 errors, 0 unconnected, 4 cosmetic warnings |
| [Board](hardware/main-controller/images) and [case](hardware/case/images) images | Pictures |

The editable KiCad and case design files are not in this repository yet.

## Main controller board

![Main controller board, top view](hardware/main-controller/images/board-top.png)

| Property | Value |
| --- | --- |
| Size | 100 × 82 mm, 1.6 mm thick |
| Layers | 2, with a ground pour on the bottom |
| Copper | 35 µm (1 oz) |
| Mounting | Four 3.2 mm holes for M3 screws |
| Smallest parts | SOT-23 and 1206, suitable for hand soldering |
| Input | 12.8 V LiFePO4 battery, 14.6 V maximum |

### Connectors

| Connector | Terminals | Connects to |
| --- | --- | --- |
| J1 | BATT+, GND | Battery, through a separate 10 A fuse at the battery |
| J2 | 12V, GND | Input of the 5 V converter module |
| J3 | 5V, GND | Output of the 5 V converter module |
| J4 | 5V, GND | Raspberry Pi power (Stage 2) |
| J5 | V1+, V1- | Valve 1 |
| J6 | V2+, V2- | Valve 2 |

The 5 V converter is a ready-made 5 V, 5 A step-down module. It is not on the board. It must accept 9–16 V input.

### Heltec pins

The socket fits a Heltec WiFi LoRa 32 **V3**. Buy the 863–928 MHz version (HTIT-WB32LA).

| GPIO | Use |
| --- | --- |
| 2 | Battery voltage ÷ 6 |
| 6 | Valve 1. HIGH opens it when SW1 is at AUTO |
| 7 | Valve 2. HIGH opens it when SW2 is at AUTO |

Battery voltage = voltage at GPIO 2 × 6. At 14.6 V the pin sees about 2.43 V.

### Jumper JP1: Heltec power source

| Position | Heltec is powered by | Use when |
| --- | --- | --- |
| CONV | The 5 V converter | Stage 1, with no USB cable connected |
| USB | The USB cable | Programming from a laptop, or connected to the Raspberry Pi |

> **Warning: move JP1 to USB before plugging in any USB cable.** With JP1 at CONV, the converter and the USB port are joined together, which can damage a laptop, the Raspberry Pi or the converter.

### Valve switches SW1 and SW2

| Position | Result |
| --- | --- |
| AUTO | The Heltec controls the valve |
| OFF (centre) | The valve stays closed |
| ON | The valve stays open, even if the Heltec is removed |

ON bypasses every software time limit. Do not leave a valve at ON unattended.

### Fuses and lights

| Part | Rating or colour | Meaning |
| --- | --- | --- |
| F1 | 5 A mini blade | Whole board |
| F2, F3 | 2 A mini blade | Valve 1, Valve 2 |
| At the battery | 10 A inline | Battery cable |
| D6 | Green | 12 V present |
| D4, D5 | Red | Valve 1 on, Valve 2 on |

If the battery is connected backwards, D1 conducts and is meant to blow F1. Replace F1 and check D1 before using the board again.

## Case

![Closed case, front left](hardware/case/images/case-front-left.png)

The case holds the main controller board. It is **not waterproof**, so it must sit inside an IP65 or better plastic box. A metal box would block the radio.

| Property | Value |
| --- | --- |
| Outside size | 106 × 88 × 32.4 mm, not counting the switch levers |
| Walls | 2.4 mm |
| Space around the board | 0.6 mm on each side |
| Material | PETG or ASA. PLA can soften in a hot outdoor box |
| Plastic needed | About 66 cm³ in total, or up to 85 g in PETG |

| Opening | For |
| --- | --- |
| Lid window | Heltec screen |
| Lid slots and holes | Valve switches, valve lights and power light |
| Left side, three slots | J2, J3 and J4 |
| Front, three slots | J1, J5 and J6 |
| Right side | USB-C cable |
| Back notch, 6 mm wide | LoRa antenna cable |
| Back and lid slots | Air vents |

### Printing

- Print the base with its floor on the bed.
- Print the lid upside down, with its flat top on the bed, so the four pillars point up.
- The files use millimetres. Print at 100% scale.

### Assembly

You need four M3 heat-set inserts for 4.0 mm holes (up to 6 mm long), four M3 × 30 mm screws, and four M3 countersunk screws to fix the base inside the outer box.

1. Press the heat-set inserts into the four corner posts of the base.
2. Fix the base inside the outer box through the four floor holes. They are 60 × 42 mm apart.
3. Place the board on the corner posts and connect the wires.
4. Set JP1, check the fuses, and fit the lid. Its pillars hold the board down.
5. Tighten the four M3 × 30 mm screws gently. They pass through the lid and board into the inserts.

**Solder the three lights last.** They must stand on long legs, with their tips about 21–23 mm above the board, to reach the lid. Use the lid to set the height, and put sleeves on the legs so they cannot touch.

The fuses, JP1 and the terminal screws can only be reached with the lid off. **Check JP1 before closing the lid**, because the USB opening can still be used when JP1 is hidden.

| Inside | Top |
| --- | --- |
| ![Case without its lid, with simplified parts](hardware/case/images/case-open.png) | ![Case lid from above](hardware/case/images/case-top.png) |

## First power-up

Use a current-limited bench supply for the first test, not the battery.

1. Check the solder joints. With a multimeter, check there is no short between 12V and GND, or between 5V and GND.
2. Leave the Heltec and Raspberry Pi off. Set JP1 to USB and both switches to OFF.
3. Set the supply to 12.8 V with a 0.5 A limit and connect it to J1. The green light should come on.
4. Connect J2 to the converter input. Set the converter output to 5.0–5.1 V **before** connecting it to J3.
5. Turn off the power and connect the converter output to J3. Turn on and measure 5 V at J4.
6. Connect a valve to J5, raise the current limit to 2 A and move SW1 to ON. The valve should open and the red light should come on. Repeat with J6 and SW2.
7. Turn off the power and plug in the Heltec with its USB-C end matching the board marking. **Attach the LoRa antenna first.** Transmitting without it can damage the radio.
8. Test AUTO by driving GPIO 6 and GPIO 7 from a small test program.

## Watering settings

These are starting values for the firmware. They have not been tested in a field.

| Setting | Value |
| --- | --- |
| LoRa band | 865–867 MHz (India) |
| Normal reading interval | 15 minutes |
| Reading interval while a valve is open | 2 minutes |
| Dry readings needed to start | 2 in a row |
| Longest single watering | 45 minutes |
| Rest before watering the same zone again | 45 minutes |
| Most watering per zone per day | 4.5 hours |
| Zones open at once | 1 |
| Reading too old to start watering | 1 hour |
| Stop limit | 1 point below the full point |
| Low battery or controller restart | Close both valves and show a fault |

The times assume laterite soil and a flow of 3,000 litres an hour. The low-battery voltage still has to be chosen during testing.

### Find the full point

1. Place the probe in the root zone, within the area wetted by a dripper.
2. Water the spot fully and let it drain for 24–48 hours.
3. The moisture reading is now the full point.

### Crop settings

Start limit = full point − the number below. For example, if the full point is 40%, tomato watering starts at 33.6%.

| Crop group | Share of available water used | Points below the full point |
| --- | --- | --- |
| Sweet pepper, onion | 30% | 4.8 |
| Banana, potato, first-year cassava | 35% | 5.6 |
| Tomato, watermelon | 40% | 6.4 |
| Brinjal, cabbage, green beans | 45% | 7.2 |
| Groundnut, cucumber, pineapple, citrus | 50% | 8.0 |
| Maize | 55% | 8.8 |
| Sugarcane, cotton, palms | 65% | 10.4 |

The shares come from [FAO Irrigation and Drainage Paper 56, Table 22](https://www.fao.org/4/X0490e/x0490e0e.htm). The points assume the soil holds 16 points of usable water, the low end of [one Indian study of lateritic soils](https://agris.fao.org/search/en/records/6471bf9c77fd37171a6e4f6e). Test your own soil.

Flooded paddy needs a water-level sensor instead. Trees need a second, deeper probe.

## Probe node (planned)

| Item | Plan |
| --- | --- |
| Controller | Heltec WiFi LoRa 32 V3 |
| Probe | DFRobot SEN0600, RS485, 5–30 V supply |
| RS485 receive, transmit, direction | GPIO 4, 5, 6 |
| Probe power switch | GPIO 7, off by default |
| Power | One lithium cell with a small solar panel |

## Known issues

- [ ] **USB and converter power can be joined.** JP1 does not stop a USB cable being plugged in while it is at CONV. Add a blocking diode or a printed warning in Rev B.
- [ ] **R5 and R8 are 100 kΩ.** The specification was 10 kΩ, which holds the valves shut more firmly during start-up. Fit 10 kΩ 1206 resistors instead. The layout does not change.
- [ ] **The Heltec socket spacing is unconfirmed.** The board uses 22.86 mm between row centres. Print the board at 100% scale and check it against a real Heltec before ordering.
- [ ] **The case has not been printed.** Its holes and connector openings match the board files, but the screen window, USB opening and switch height need checking with real parts.
- [ ] **JP1 is hidden inside the closed case**, while the USB port stays reachable. This makes the first issue easier to miss.
- [ ] Four labels (V1+, V2+, BATT+ and 12V) slightly overlap connector outlines. This is cosmetic.
- [ ] The schematic title block has no title, date or revision.

## Safety

- Never switch a mains pump with this board. Have a licensed electrician fit a contactor, earthing and earth-leakage protection.
- Never run a pump against two closed valves. Fit a pressure switch or a return line.
- Use only a charge controller set for LiFePO4.
- Fit a manual bypass valve so crops can be watered if the electronics fail.

## Licence

No licence has been chosen yet, so all rights are reserved by the author.
