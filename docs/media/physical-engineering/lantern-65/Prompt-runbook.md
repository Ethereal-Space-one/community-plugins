# Engineer a 65 mm quad in Codex Desktop

Use a Codex chat with the Physical Engineering plugin enabled, a local project folder, and the prepared CAD runtime. The walkthrough takes 3:14 to play. Original design authoring and computational geometry checks run on their own clock. For a live session with a fixed speaking slot, use the stage MP4 with the timed read-along. The editable kit also supports an independent rebuild during questions.

## Prepare the demonstration

1. Extract `Lantern-65-design-kit.zip`. Follow `Runtime/README.md` in the kit to prepare the pinned CAD environment and enable Physical Engineering. Check that the plugin lists version `0.3.0-preview.2`. The optional PCBA Engineering companion is used for the separate flight-controller workflow.
2. In Terminal, from the extracted directory containing `Aircraft` and `Flight-controller`, run the following. The new project starts empty. The single board input sits alongside it. The temporary folder prevents earlier renderings or sample aircraft from becoming design inputs.

```sh
demo_root=$(mktemp -d "${TMPDIR:-/tmp}/lantern-live.XXXXXX")
mkdir "$demo_root/Project" "$demo_root/Inputs"
cp Flight-controller/assembly/Whoop-F405-A-mechanical.step "$demo_root/Inputs/"
ls -A "$demo_root/Project"
printf 'Open this project in Desktop: %s\n' "$demo_root"
```

3. Open that folder in Codex Desktop. Start a new local Codex chat and select Physical Engineering in the plugin picker. Give the chat the prepared runtime's absolute path if you installed it outside the default cache. Keep the chat on the left and open the requested source, CAD or workbook on the right.
4. Leave the unpacked kit outside this workspace. The only design CAD visible to the new author should be the populated controller. The four motors, props, camera and power electronics are purchased parts whose envelopes and source documents the chat will need.

## First prompt · establish the mechanical interfaces

```text
Use Physical Engineering to engineer an original indoor 65 mm guarded quadcopter in the empty Project folder. Start with the general assembly initializer. Write the airframe, camera canopy and removable lower carrier as new editable CAD. No aircraft starter, previous recipe, frame mesh or commercial frame drawing. The only supplied CAD is Inputs/Whoop-F405-A-mechanical.step, our existing custom flight controller. Preserve its coordinate system and all board features.

Use four BETAFPV 0702SE II 27000KV motors and four 31 mm propellers. Opposite shafts must be 65 mm apart. Inspect the motor manufacturer's mounting drawing before placing the seats. Identify three M1.4 screws per motor, their bolt circle, shaft relief, wire access and supplier assumptions. Choose credible purchasable electronics, document mechanical envelopes, and put unmodeled hardware or wiring in the BOM.

Show the initialized directory, the motor station layout and your first independent frame export in this chat. Save inspectable feature stages for the four axes, drilled seats, connected booms and center spine, and guarded frame. Open the editable motor-seat source alongside the chat. Pause at the first candidate so I can inspect it.
```

**On screen** Open one motor seat. Find its three small holes, the shaft relief, and the open lead exit. Pull back until the audience can see the path from that seat through its boom to the center of the aircraft. In the recorded design the printable clearances were Ø1.55 mm on a Ø6.60 mm bolt circle. The motor mounting pattern comes from BETAFPV. [Motor specifications and drawing](https://betafpv.com/products/0702-ii-brushless-motors)

## Second prompt · try to break the first design

```text
Keep the first source, STEP and measurements, even if they fail. Reopen the exported geometry independently and measure all four motor patterns, both opposing diagonals, open wire reliefs and connected structure. At the installed blade height, sweep the complete Ø31 mm rotor. Allow its center to move by up to 0.50 mm in any lateral direction. Require at least 0.80 mm remaining to fixed structure and 0.50 mm of rim above the modeled blade envelope.

Show the nearest points and the worst station. If any check fails, change the airframe and repeat from a new export with the same assumptions. Preserve every result and show the geometric cost of the change. Estimate bare-frame mass from measured solid volume and a named sintered nylon density. Give me the candidate and accepted feature views in the CAD panel.
```

**On screen** Ask the audience what clearance remains if a centered prop has 0.80 mm and the axis can move 0.50 mm. Let them answer before opening the measurement. The filmed run went from 0.30 to 0.90 mm residual clearance. A new design can pass on its first try. Report its actual result and let its geometry determine the next change.

## Third prompt · install the real board

```text
Mount the supplied populated F405 model on four serviceable grommets. Install the camera, purchased electronics, battery and motors around it. Model the actual board leaves when checking the frame. Require zero solid intersections and at least 0.50 mm between the rigid frame and populated controller; exclude intended contact at separately identified grommets and fasteners. Show the worst points and identify the interfering physical features. Keep the wheelbase, motor interfaces and already accepted rotor dimensions fixed during the repair.

Complete a detachable electronics carrier and camera canopy, check the service path and rerun all four rotor checks with the fixed hardware installed. Indicate the purchased envelopes or flexible items the collision model cannot resolve. Show the complete assembly, select the flight controller, and then explode the five service groups.
```

**On screen** In the filmed run, the board clipped four guard walls. After cutting reliefs the nearest gap moved to the nose and measured 0.429 mm. Relieving the nose post brought it to 0.695 mm. Hold on the closest pair. The earlier zero-overlap result still missed the 0.500 mm drawing requirement.

## Fourth prompt · hand off and reproduce

```text
Use Physical Engineering's normal assembly build and verification commands. Produce the full named STEP, printable STLs for the three new parts, a colored GLB, offline interactive viewer, board interface guide, and a formatted two-sheet Excel BOM plus CSV. Reconcile installed occurrences to fitted quantities and identify what is already included in each purchased pack. Keep source links, assumptions and remaining bench work next to the relevant part.

Rebuild from the delivered editable source in a separate empty directory. Compare the print meshes, GLB and BOM by content and the STEP by reimported geometry. Show the actual pass/fail results, then open the print mesh and the purchasing workbook in this chat. End with the tests that require a physical prototype.
```

**On screen** Compare four installed motors and twelve fitted motor screws with one orderable pack. The filmed assembly reconciles 53 modeled occurrences across 21 BOM lines. Seven additional installed lines are documented without rigid CAD. The workbook contains 28 installed lines and 11 bench lines.

## Replay the released design on stage

With the extracted kit open as a separate Desktop project and the pinned runtime available, paste this into a Codex chat.

```text
Use Physical Engineering to rebuild the design in Aircraft by running its shipped rebuild.sh with a new empty destination outside the kit. Use the prepared runtime and run the provided Evidence/compare.py comparison as described in Runtime/README.md. Show the rebuild results. Open the production STEP, the last frame feature, the before/after board fit and bom.xlsx, in that order. Identify which quantities are measurements, which are material-based estimates, and which only hardware can establish.
```

For the PCB close-up, open `Flight-controller/design/Whoop-F405-A.kicad_pcb`. Inspect the gyro connection and the four logic outputs to the purchased ESC. `Runtime/rebuild-flight-controller.sh` reproduces the KiCad exports in the prepared image. Gerbers, drill, BOM and CPL are under `Flight-controller/fabrication`. The controller was designed earlier and deliberately held fixed during airframe authoring.

**Physical follow-through** Weigh the first frame, dry-fit the twelve motor screws, verify lead clearance and measure rotating prop clearances by hand with power disconnected. Electrical bring-up, current and thermal measurements, thrust and flight qualification remain open. The 0.50 mm lateral travel is a design allowance. The 7.98 g figure is an estimate for the bare PA12 frame. [EOS material data](https://www.epfl.ch/schools/sti/ateliers/wp-content/uploads/2019/07/sls_PA2200_EOS-1.pdf)
