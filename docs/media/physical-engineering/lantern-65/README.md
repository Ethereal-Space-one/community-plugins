# Lantern 65 · Engineering a quad in Codex

[Play the narrated or silent stage edition](https://github.com/openai/community-plugins/pull/61#lantern-65--engineering-a-quad-from-scratch-in-codex). Both run **3:14**. Use the [timed presenter script](Read-along.pdf), its [editable text](Read-along.md) and the [copy-and-paste Desktop prompts](Prompt-runbook.md).

![Digital prototype of the Lantern 65 showing four windowed guards, its camera cage and the populated flight controller](Lantern-65.png)

Codex started in an empty project with the general Physical Engineering initializer, a populated F405 board from an earlier KiCad design and published interfaces for purchased parts. It wrote the airframe, canopy and removable lower carrier. The film follows that actual Codex session and shows technical close-ups generated from its CAD and board files. The aircraft remained a digital prototype throughout the recording.

The [complete design kit](Lantern-65-design-kit.zip) includes the editable aircraft source, four exportable frame feature stages, named assembly STEP, three printable meshes, offline viewer, sourcing workbook and native KiCad design with fabrication files. Open `Runtime/README.md` for the verified rebuild. The [prompt runbook](Prompt-runbook.md) also covers authoring a different airframe from a blank project.

**Design kit SHA-256** `12611edd420a19b85a1fed6812c8255ee03bce611682c1f5fa398e4e8b81d6df`

| Design question | Result from exported geometry |
| --- | --- |
| Do the motors have real mounts? | Both opposing shaft diagonals are 65.00 mm. All four seats have three Ø1.55 mm clearance holes on Ø6.60 mm circles, central shaft clearance and an open wire exit. |
| Can a prop clear its guard after an allowed shaft offset? | All four Ø31 mm rotor envelopes went from 0.30 mm to 0.90 mm residual clearance with a 0.50 mm lateral offset, exceeding the 0.80 mm requirement. |
| Does the already designed board fit? | Six intersections totaled 15.189 mm³. Four reliefs removed overlap but left only 0.429 mm at the nose. A scallop increased the minimum separation to 0.695 mm. The required gap was 0.500 mm. |
| What reaches the print shop? | The released frame STL has 20,762 triangles, one closed component and zero degenerate faces. Its volume is within 0.074% of the solid STEP. Estimated bare PA12 frame mass is 7.98 g. |
| Can someone else rebuild it? | The three print meshes, colored assembly and formatted BOM reproduced byte for byte. All 96 installed solid boundaries matched in the independently re-exported STEP. |
| What goes on the shopping list? | 53 modeled occurrences reconcile to 21 fitted BOM lines. Seven further installed lines and 11 bench lines are documented. The custom four-layer board has a separate procurement and placement package for its 26 fitted devices. |

The motor geometry and pack quantities come from BETAFPV. The mass estimate uses the EOS reference density of 0.93 g/cm³ for laser-sintered PA 2200. Harness routing, as-built clearances, actual mass, board bring-up and flight require physical hardware. [BETAFPV motor drawing and package](https://betafpv.com/products/0702-ii-brushless-motors) · [EOS PA 2200 data](https://www.epfl.ch/schools/sti/ateliers/wp-content/uploads/2019/07/sls_PA2200_EOS-1.pdf)
