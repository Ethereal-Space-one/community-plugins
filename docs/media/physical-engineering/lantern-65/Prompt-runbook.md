# Present Lantern 65 in Codex Desktop

The five-minute film joins two related engineering sessions. The earlier session designed and routed **Whoop F405 Rev A** in KiCad. The later Desktop turn started with an empty airframe folder, imported that populated board, and built **Lantern 65** in 31 minutes 44 seconds. The native MOTOR4 repair in the film is a later, repeatable exercise on a copy of the released board. The original PCB design time was not measured.

Use **A** for live design work starting from briefs. Use **B** to match the film with the released files. Allow time outside the speaking slot for authoring, software installation and full rebuilds. [Video, presenter script and kit](README.md)

## A. Author both designs from briefs

In ChatGPT Desktop, select **Codex**, open a new local folder and choose **Physical Engineering 0.3.0-preview.2** and **PCBA Engineering 0.1.3** in the plugin picker. Prepare the CAD and KiCad runtimes using `Runtime/README.md` from the unpacked kit. Keep the kit, earlier design files and supplier correspondence outside the design workspace. Start with two empty folders, `Board/` and `Aircraft/`. Run the first two prompts in the same workspace, in separate chats if desired. [Desktop navigation](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)

<details>
<summary>Keep an existing community marketplace and add the rehearsal version alongside it</summary>

Use this one-time setup if Codex reports that `community-plugins` is already registered from a different source and its Physical Engineering version differs. Open Terminal in a persistent folder outside both the design kit and the blank project. The following creates a sparse checkout at the exact rehearsal revision, gives the local catalog its own name, and installs its two plugins. Choose both engineering plugins from **Lantern 65 demo** for this rehearsal. On subsequent runs, select the installed plugin.

```sh
(
set -eu
lantern_market="$PWD/lantern-65-marketplace"
test ! -e "$lantern_market"
git init -q "$lantern_market"
git -C "$lantern_market" sparse-checkout set .agents/plugins plugins/physical-engineering plugins/pcba-engineering
git -C "$lantern_market" fetch -q --depth=1 --filter=blob:none https://github.com/openai/community-plugins.git 4ae559565e4364680b7624660faa13d6f2069a1b
git -C "$lantern_market" checkout -q --detach FETCH_HEAD
node - "$lantern_market/.agents/plugins/marketplace.json" <<'JS'
const fs = require('node:fs');
const file = process.argv[2];
const catalog = JSON.parse(fs.readFileSync(file, 'utf8'));
catalog.name = 'lantern-65-demo';
catalog.interface.displayName = 'Lantern 65 demo';
catalog.plugins = catalog.plugins.filter(p => ['physical-engineering', 'pcba-engineering'].includes(p.name));
if (catalog.plugins.length !== 2) throw Error('Expected both engineering plugins');
fs.writeFileSync(file, JSON.stringify(catalog, null, 2) + '\n');
JS
codex plugin marketplace add "$lantern_market"
codex plugin add physical-engineering@lantern-65-demo
codex plugin add pcba-engineering@lantern-65-demo
codex plugin list --marketplace lantern-65-demo --json
)
```

The expected versions are Physical Engineering `0.3.0-preview.2` and PCBA Engineering `0.1.3`. Keep the `lantern-65-marketplace` directory where you created it. Codex uses that path as the local catalog source.

</details>

### Establish the shared mechanical interface

```text
In Aircraft/, use Physical Engineering’s general assembly initializer and author a new 65 mm indoor quad. Put four 0702SE II 27000 KV motors on 65 mm opposing diagonals and fit Ø31 mm props. Check BETAFPV’s mount drawing. Build one drilled seat and wire exit, then the four seats, connecting arms and guards. Reserve four Ø3.00 mm controller grommet holes on a 26 mm square rotated 45°. Save the editable source, first solid STEP and inspectable feature stages.
```

### Design the controller in native KiCad

```text
Start a new KiCad project in the empty Board/ folder. Design the schematic and routed four-layer 0.80 mm board from the brief and manufacturer data. Use an STM32F405RGT6, SPI ICM-42688-P, 3.0 V regulator, SWD, receiver UART and four timer outputs to a separate 1S ESC. Use the agreed four-hole mounting interface. Select orderable parts, lay out and route them. Keep early ERC, DRC and connectivity reports. Show the IMU path and MOTOR4 from PB9 on U1 pin 62 to TP4 pad 1. Export the populated mechanical STEP, Gerbers, drills, BOM and top placement CSV.
```

KiCad supplies the editable schematic, layout, rule checks and fabrication exports. Use PCBA Engineering to cross-check the BOM, placement, designators and documentation. The camera, radio receiver, video transmitter and motor-drive stage are purchased modules.

In the film, the newly generated placement has pads and zero routed tracks. The original router session restored 374 segments and 27 vias on that newly generated board. The original postprocessing completed the inner planes and routing at 399 segments and 51 vias. Its copper, pad nets and positions, outline and both filled-plane boundaries matched the released design. The main design kit contains the editable design and native export tools. The [routing replay](#recreate-the-board-from-placement-and-the-saved-route) recreates these intermediate stages. The MOTOR4 exercise below starts with the released board.

### Test and revise the assembly

```text
Install the populated STEP just exported from Board/. Build the camera canopy and removable lower carrier. Reimport the actual assembly and test both diagonals, every motor hole pattern, and the full Ø31 mm rotor sweep across 0.50 mm lateral axis travel. Require ≥0.80 mm clearance to fixed structure and ≥0.50 mm rim above the blade envelope. Check every populated board leaf against the rigid frame for zero overlap and ≥0.50 mm separation, excluding intended grommet and fastener contact. Preserve failed exports and nearest points. Make local CAD changes and rerun unchanged checks.
```

### Deliver and price the prototype

```text
Build the source handoff, three print meshes, installed STEP, colored GLB, offline exploded viewer and procurement workbook. Separate installed quantities, supplier packs, bench items and the controller’s child BOM. Rebuild the aircraft and controller in fresh folders and compare the delivered artifacts. Prepare an RFQ draft for five depaneled top-assembled boards with the exact BOM and CPL. Specify 0.80 mm four-layer FR-4, 1 oz outer/0.5 oz inner copper, lead-free ENIG and itemized freight and taxes. Leave the request as a draft. Show the remaining power-off fit checks.
```

The prompts define acceptance limits. Let the fresh exports supply the measurements. The flight controller a new author produces can differ from the one in the film. [Motor specifications and dimension drawing](https://betafpv.com/products/0702-ii-brushless-motors)

## B. Rehearse the exact released design

Unpack [the design kit](Lantern-65-design-kit.zip). Open Terminal in its `Lantern-65/` folder, alongside `Aircraft` and `Flight-controller`. Follow `Runtime/README.md` to prepare the pinned Apple-silicon CAD runtime and KiCad 9.0.2 Docker image. For the interactive repair, also install **KiCad 9.0.2 with PCB Editor and kicad-cli**. The GUI and native CLI steps below use that version on your workstation. The kit’s container runner works without a local KiCad GUI for unattended rebuilds.

```sh
kit="$PWD"
work=$(mktemp -d "${TMPDIR:-/tmp}/lantern-stage.XXXXXX")
shasum -a 256 -c SHA256SUMS
cp -R Flight-controller "$work/FC-repair"
```

### Rebuild the two released sources

In the same shell, set `PE_RUNTIME` to the prepared CAD environment. Its default is `$HOME/.cache/physical-engineering/runtime`. Choose new destinations on each run.

```sh
export PE_RUNTIME="${PE_RUNTIME:-$HOME/.cache/physical-engineering/runtime}"
export PATH="$PE_RUNTIME/bin:$PATH"
sh Aircraft/rebuild.sh "$work/aircraft-from-source"
python3 "$work/aircraft-from-source/source/scripts/engineering.py" assembly-verify "$work/aircraft-from-source"
python3 Evidence/compare.py Aircraft "$work/aircraft-from-source" Flight-controller "$work/aircraft-receipt.json"
"$PE_RUNTIME/bin/python" Evidence/compare-solids.py Aircraft/assembly.step "$work/aircraft-from-source/assembly.step" "$work/solid-receipt.json"
sh Runtime/rebuild-flight-controller.sh Flight-controller "$work/controller-from-source"
```

The recorded public edition passed 63 checks and matched 96 installed solid boundaries. The original controller has 22 nets, 399 track segments, 51 vias, and 26 fitted devices across 11 manufacturer part numbers. Compare checks and solid geometry when STEP headers or serialization differ. For the native board, read `Flight-controller/evidence/independent-readback.json` and the new receipt at `$work/controller-from-source/evidence/independent-readback.json`.

For a local KiCad 9.0.2 installation with its standard libraries on the search path, the corresponding native board commands are `sh tools/export.sh` followed by `python3 tools/readback.py`. Run them from a separate copy of the `Flight-controller/` folder. To see the procurement/placement consistency check in Desktop, ask PCBA Engineering to run its `verify-handoff` command on `Flight-controller/assembly-documents/` and open the resulting checks beside `assembly-guide.html`.

### Recreate the board from placement and the saved route

Download the [F405 routing source replay](F405-source-replay.zip) and extract it beside `Lantern-65/`. With the pinned Docker image prepared above, run this from the parent directory that contains both extracted folders. Choose a fresh output name on each run.

```sh
sh F405-source-replay/replay.sh Lantern-65 F405-replay-output
```

The replay generates the schematic, footprints and placed board, imports the original saved routing session, and applies the plane and stitching edits. Inspect the intermediate boards in `F405-replay-output/Board/` and the electrical checks in `F405-replay-output/reports/`. The released PCB enters the container after generation for comparison. The saved session preserves the router’s original choices.

### Open and repair one real connection

Open **only the scratch copy** `$work/FC-repair/design/Whoop-F405-A.kicad_pro` in KiCad 9.0.2. Launch PCB Editor, select **F.Cu**, and zoom to **TP4** above the MCU. On the released board, MOTOR4 consists of two 0.15 mm front-copper segments and no vias. Hover over each segment away from its pad and delete the segment, one at a time; leave both pads in place. Save. The repair geometry is in the native board’s absolute millimetre coordinates:

| Feature | X | Y |
| --- | ---: | ---: |
| TP4 pad 1 | 101.500 | 87.700 |
| Released route bend | 95.350 | 93.850 |
| U1 pad 62, PB9 | 95.350 | 95.825 |

<details>
<summary>Prepare the exact open automatically before presenting</summary>

Use this instead of deleting the two tracks by hand. Close PCB Editor first. The script operates on the named scratch copy, verifies the released file digest, and removes only the two recorded segment IDs. Reopen the scratch project to show the failed DRC and route it live.

```sh
python3 - "$work/FC-repair/design/Whoop-F405-A.kicad_pcb" <<'PY'
from hashlib import sha256
from pathlib import Path
import re, sys

p = Path(sys.argv[1])
assert p.parent.parent.name == "FC-repair"
source = p.read_bytes()
assert sha256(source).hexdigest() == "bbed30bc884437d3f63e732b3ea802018facbd4d30c8c9785b105fc5a3fcd8b2"
segments = re.compile(rb"^\t\(segment\n(?:\t\t[^\n]+\n)+\t\)\n", re.M)
ids = [b"6211a643-4132-4ae5-a6b8-3fb0b8e285d2", b"da7fb062-4eb8-4fbb-af6b-afc7f7859391"]
for uid in ids:
    matches = [m.group() for m in segments.finditer(source) if uid in m.group()]
    assert len(matches) == 1 and b'(net 13)' in matches[0] and b'(layer "F.Cu")' in matches[0]
    source = source.replace(matches[0], b"", 1)
p.write_bytes(source)
PY
```

</details>

Run **Inspect → Design Rules Checker → Run DRC**; inspect **Unconnected Items**. For a machine-readable second check, run this in the same shell. The open version should return exit code 5 and exactly one missing connection linking U1 pad 62 with TP4 pad 1.

```sh
kicad-cli version
pcb="$work/FC-repair/design/Whoop-F405-A.kicad_pcb"
check_route() {
  kicad-cli pcb drc --all-track-errors --schematic-parity --severity-all \
    --exit-code-violations --format json -o "$1" "$pcb"
}
check_route "$work/motor4-open.json"
```

Close the DRC dialog. Hover over TP4 pad 1, press **X** to route a single track, follow the ratsnest to U1 pad 62, and click when KiCad snaps to the pad. Press **Esc** twice, save and rerun DRC.

```sh
check_route "$work/motor4-repaired.json"
python3 - "$work/motor4-open.json" "$work/motor4-repaired.json" <<'PY'
import json, sys
for path in sys.argv[1:]:
    with open(path) as stream:
        report = json.load(stream)
    print(path, {key: len(report[key]) for key in
                 ("unconnected_items", "violations", "schematic_parity")})
PY
```

The recorded repair returned exit code 0, with zero opens, violations and parity errors. KiCad restored two segments totaling 10.67241 mm. The other copper and all pad geometry matched the original. A different clean routing gesture may reach the same pads with another legal path.

### Show the fit, the exploded stack and the purchasing decision

Paste this in Codex Desktop with the extracted kit open. The measurements below are presenter cues and stay outside the prompt.

```text
Open Aircraft/features in order. Show where the guard meets the board on the first failing frame, then show the local repairs and compare the exported distances. Open Aircraft/viewer.html and select Exploded. Identify the five groups and the purchased envelopes. Open Procurement/Lantern-65-BOM.xlsx and the controller’s fabrication ZIP, BOM and CPL. Show how component order codes and board coordinates identify the IMU.
```

| Open from the kit | What to show |
| --- | --- |
| `Aircraft/features/`, then `Aircraft/boards/before-after.json` | Drilled seats, booms, spine and ducts. The recorded residual prop clearance increased from 0.30 to 0.90 mm at 0.50 mm offset; both shaft diagonals stayed at 65.00 mm. |
| `Aircraft/boards/pcb-frame-fit.json` and `Aircraft/boards/board-window-trial/` | Six original intersections, local wall reliefs, then a nose-post scallop. The intermediate 0.429 mm gap missed the 0.500 mm requirement. Final gap was 0.695 mm. |
| `Aircraft/viewer.html` → **Exploded** | Airframe, propulsion, flight control, camera pod and service carrier. The component STEP hierarchy preserves their installed coordinates. |
| `Procurement/Lantern-65-BOM.xlsx` and `Flight-controller/fabrication/jlc/` | 28 installed and 11 bench lines; 26 devices on the single controller. Compare U2, ICM-42688-P, order code C1850418, with its top-side placement at X +7.20, Y −3.10 mm relative to board center. |

JLCPCB’s preliminary figure was **US$237.32 for five**. The estimate selected 1.60 mm and leaded HASL. The released board calls for 0.80 mm and lead-free ENIG. The correction was requested; delivery charges, taxes, duties and a conforming quote remained open at recording.

**Before applying power**, dry-fit the unpowered board, grommets and fasteners. Check motor screw engagement and lead clearance, rotate each prop by hand, compare guard gaps, and weigh the printed frame. The 7.98 g figure comes from solid volume and a PA12 density assumption. Electrical bring-up, loaded current, thermal margin and flight require hardware. [PA 2200 material data](https://www.epfl.ch/schools/sti/ateliers/wp-content/uploads/2019/07/sls_PA2200_EOS-1.pdf)
