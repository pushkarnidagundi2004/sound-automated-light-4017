# Sound-Automated Light System Using 4017 IC

Course project for **BECE102L – Digital System Design** at **VIT Chennai** (November 2023), supervised by **Dr. Lakshmi B**.

## Collaboration & Role
- **Team:** Pushkar Nidagundi (22BEC1231), P Aashi Apuurvaa (22BEC1212), Lakshmanan (22BEC1514), Sahnaaz Mariam (22BLC1381)
- **Context:** Group academic coursework; verify teammate consent before public distribution if required by your team.

## Overview
A sound-triggered switching circuit built around a **CD4017 decade counter IC**, a condenser microphone, **BC547** transistor stages, resistors, LEDs, and a 9V relay stage to toggle an indicator/load on claps or snaps.

## Circuit & Documentation
- Full report: [`docs/Sound-Automated Light System Using 4017 IC final.pdf`](docs/Sound-Automated Light System Using 4017 IC final.pdf)
- Schematic (from report): `R3 = 100kΩ` bias on `MIC1`, two `BC547` stages (`Q2`, `Q1`) with `1kΩ` collector loads feeding `4017` clock pin `14`, outputs `Q0`/`Q1` (pins `2`, `3`) driving LEDs via `330Ω` resistors, pin `15` tied to reset/feedback path per the report diagram, and `9V` supply.
- Demo video: https://youtu.be/MCGefsMdNqo

## Hardware Notes & Caveats
- **Materials mismatch in original notes:** `Materials Required.docx` lists a `9V` relay, `1kΩ` variable resistor, `10kΩ` resistors, solder paste, and a mains light bulb/socket, whereas the report schematic shows LEDs with `330Ω` resistors and omits a flyback diode/optocoupler isolation stage for AC mains.
- **Safety:** Do not wire AC mains loads on a breadboard or exposed zero-PCB without proper isolation, enclosure, and fuse protection.

## Repository Contents
- `docs/MATERIALS.md` — Bill of materials from course notes
- `docs/APPLICATIONS.md` — Target use cases from course notes
- `LICENSE` — MIT License