# Lantern 65 · From controller schematic to guarded quad

[Play the narrated film or silent stage edition](https://github.com/openai/community-plugins/pull/61#lantern-65--engineering-a-quad-from-scratch-in-codex). The five-minute walkthrough follows an original flight controller in KiCad, the airframe designed around it, and the fabrication quote that came back with the wrong board thickness. Use the [timed read-along](Read-along.pdf), [editable script](Read-along.md) or [presenter prompts and exact rehearsal commands](Prompt-runbook.md).

![Lantern 65 digital prototype with four windowed guards, camera canopy and original flight controller](Lantern-65.png)

The controller came first. Its native KiCad schematic and four-layer board were authored in an earlier session. The later 31-minute, 44-second Desktop turn started with an empty airframe project, the populated controller STEP and published interfaces for the purchased parts. Codex designed the one-piece frame, camera canopy and removable lower carrier. The native MOTOR4 repair is a separate, deliberately opened route on a scratch copy of the released PCB.

## Verify the film’s checkpoints

| Checkpoint | Evidence in the design kit |
| --- | --- |
| Grow a frame from the motor mount | `Aircraft/features/` contains the axes, drilled seats, arms and completed guard frame. Both opposing motor diagonals measure 65.00 mm. Each seat has three Ø1.55 mm mounting bores on a Ø6.60 mm circle and a wire exit. |
| Check the guarded sweep | `Aircraft/reviews/rotor.json` and `Aircraft/boards/before-after.json` show the 31 mm rotor with 0.50 mm allowed lateral movement. Clearance increased from 0.30 mm to 0.90 mm against a fixed 0.80 mm limit. |
| Place and route real copper | The empty native board became a placed design with pads and no routed tracks. Importing the original router session yielded 374 segments and 27 vias. The original postprocessing added the inner planes and completed the routing at 399 segments and 51 vias. Independent readback matched the released copper, pad nets and positions, outline and both filled-plane boundaries. `Flight-controller/design/` contains the resulting schematic and PCB. |
| Repair one connection in native KiCad | The released design has 22 nets. In the later rehearsal, opening MOTOR4 produced one disconnected pair. Routing TP4 pad 1 to U1 pin 62 in PCB Editor cleared it. [Reproduce the repair](Prompt-runbook.md#open-and-repair-one-real-connection) |
| Install the populated board | Six intersections totaled 15.189 mm³. Four wall reliefs cleared the intersections but left a 0.429 mm gap at one nose post. A local scallop increased the minimum to 0.695 mm against a 0.500 mm requirement. See `Aircraft/boards/pcb-frame-fit.json` and its earlier candidates. |
| Inspect the whole aircraft | Open `Aircraft/viewer.html` and select **Exploded** to separate the airframe, propulsion, flight control, camera pod and service carrier. The three STLs cover the frame, canopy and carrier. The bare frame’s calculated mass is 7.98 g at the stated PA12 density. |
| Turn design files into a quote | `Procurement/Lantern-65-BOM.xlsx` contains 28 installed and 11 bench lines, plus 11 exact part numbers for 26 controller placements. The Gerber/drill archive and assembly BOM/CPL were used to request five populated boards. JLCPCB’s preliminary **US$237.32** selected 1.60 mm and leaded HASL. A correction requested 0.80 mm and lead-free ENIG. Freight, tax, duties and a revised price were outstanding at recording. |
| Rebuild the release | `Runtime/README.md` contains the prepared-runtime commands. All 63 assembly checks passed. The print meshes, colored GLB and native BOM reproduced byte for byte; all 96 installed solid boundaries matched after STEP reimport. `Evidence/` holds the receipts. |

Download and extract the [complete design kit](Lantern-65-design-kit.zip). It includes editable aircraft and native controller sources, individual STEP and print files, an offline viewer, a sourcing workbook and independent checks. The [runbook](Prompt-runbook.md) separates a fresh design session from a faithful replay of those files.

To replay the complete original routing, extract the [F405 source supplement](F405-source-replay.zip) beside `Lantern-65/`. With the kit’s KiCad 9.0.2 Docker image prepared, run this command from their shared parent directory. It writes three editable board stages and their verification reports to a new directory.

```sh
sh F405-source-replay/replay.sh Lantern-65 F405-replay-output
```

**Routing supplement SHA-256** `51a2bdf32d5c4fc0023664fad07a3d7a4930a5ce57b9482d1375dbf3295dca9f`

**Design kit SHA-256** `12611edd420a19b85a1fed6812c8255ee03bce611682c1f5fa398e4e8b81d6df`

The supplier model dimensions and frame-mass estimate have stated assumptions. A physical build still needs dry fit, measured mass and clearances, props-off electrical bring-up, current and thermal measurements and flight qualification. [Motor specification and drawing](https://betafpv.com/products/0702-ii-brushless-motors) · [EOS PA 2200 material data](https://www.epfl.ch/schools/sti/ateliers/wp-content/uploads/2019/07/sls_PA2200_EOS-1.pdf)
