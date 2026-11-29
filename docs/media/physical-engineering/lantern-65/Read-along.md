# Lantern 65 · Presenter read-along

Play the five-minute silent stage edition from 0:00. The time at left marks the beginning of each speaking cue. The italic line describes the picture.

## 0:00–0:17 · An empty airframe project

*Open on the aircraft, then let the blank-project brief land.*

This quad measures 65 mm from one motor shaft to the opposite one. Inside those four guards sits a custom flight controller. How much room do its parts actually have?

## 0:17–0:34 · Build one motor seat

*Point to the notch after the three small holes appear.*

The airframe starts with four points and a motor drawing. Watch one corner. Three screws sit on a 6.6 mm bolt circle. The middle opening clears the shaft. The notch lets the motor wires out.

## 0:34–0:49 · Join four corners

*Follow one boom from the seat into the center.*

The same editable motor seat appears at all four corners. Tapered arms carry the loads back to the center. Codex cuts the screw holes after joining the ribs, so none of them gets plugged.

## 0:49–1:07 · Test a displaced propeller

*Hold through the original source diff and the measured result.*

The first guard gives a centered prop 0.80 mm. Shift the axis half a millimeter and only 0.30 mm remains. Codex widens the guard, then repeats the test. Every rotor now clears it by 0.90 mm.

## 1:07–1:24 · Design the flight controller

*Let the engineering chat give way to the schematic and the gyro pins.*

In an earlier session, Codex designed this controller from an empty KiCad board. Its STM32F405 reads the gyro and accelerometer. Four signal lines lead to a separate speed controller for the motors.

## 1:24–1:42 · Place parts and route copper

*Point to the processor and gyro. Read the reports in order.*

Here are the placements. The parts have pads, but there are no tracks joining them yet. The fine lines show the missing connections. Here comes the original routing solution. Codex adds the inner planes and vias. The copper matches the release.

## 1:42–1:57 · Route the fourth motor command

*Let the cursor carry the explanation as the route progresses.*

We opened MOTOR4 on a copy of the board. KiCad sees one missing connection. Start at TP4, the signal pad for the external ESC. Follow the copper toward processor pin 62.

## 1:57–2:13 · Verify the new route

*Wait for the trace to land, then for the KiCad results.*

The track lands on U1. Two segments of top-layer copper span 10.67 mm. Save the board and check again. Zero opens. Zero rule violations. The layout matches the schematic.

## 2:13–2:32 · Bring the board into the frame

*Point at the four mounting ears as the PCB enters the aircraft.*

All 26 devices come with the controller when we import its populated model. The four mounting holes line up. Look at the outer edges. A board can sit on every mount and still cut through the frame.

## 2:32–2:56 · Find the last collision

*Let the nose detail appear before reading the final gap.*

The first fit has six intersections. Four reliefs in the guard walls clear the overlap, but a nose post still sits too close. We asked for 0.500 mm. The gap is only 0.429. A scallop in that post takes it to 0.695 mm.

## 2:56–3:13 · Take the aircraft apart

*Let each group separate before naming the next.*

Follow the green board as the aircraft comes apart. The camera canopy lifts. The controller rises off four grommets. Below the frame, the removable carrier holds the speed controller and battery.

## 3:13–3:30 · Put the flight stack back

*Hold on the labeled stack, then follow the board down.*

The processor and motion sensor ride on the upper board. Motor power runs through the separate speed controller underneath. As the stack comes together, watch the green board settle onto the four mounts we just checked.

## 3:30–3:47 · Inspect what gets printed

*Follow the cutting plane through the seat and the guard.*

This section comes from the print mesh. Down low are the screw holes and wire exits. Higher up, guard walls surround the blade sweep. The frame, camera canopy and lower carrier each have a separate print file.

## 3:47–4:03 · Count the parts

*Switch from the fitted screw row to the board components.*

Four motors need twelve mounting screws. One motor pack supplies all twelve. The workbook counts the fitted screws and identifies the box to buy. The controller tab lists eleven exact parts for its 26 placements.

## 4:03–4:13 · Open the shop files

*Follow the actual fabrication layers on screen.*

The board shop gets four copper layers, the board outline, and separate drill files for plated vias and the four unplated mounting holes.

## 4:13–4:23 · Locate the components

*Follow the processor and gyro between the two files.*

The bill of materials says what to buy. The placement file tells the assembler where each device goes and which way it faces.

## 4:23–4:33 · Read the quote

*Give the price and quantity a beat.*

Five populated boards came to $237.32. The estimate left freight and tax open.

## 4:33–4:43 · Catch the stack-up mismatch

*Point to thickness, then finish.*

We specified 0.80 mm and a gold finish. They quoted twice the thickness and leaded solder. We requested a correction.

## 4:43–5:00 · Hand off the design

*Hold on the rebuilt aircraft through the last sentence.*

We rebuilt the kit. All 96 solids matched. The print meshes and purchasing workbook matched byte for byte. Next comes the bench. Weigh the frame, turn the props by hand with power off, then bring up the controller.
