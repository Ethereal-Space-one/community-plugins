# Lantern 65 · Presenter read-along

Start the stage film at 0:00. Read the spoken copy at each time mark. The italic lines describe the picture.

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

## 1:07–1:19 · Start the controller in Codex

*Let the empty project and controller brief come into view.*

Inside that frame we need a board that senses motion and commands four motors. Codex starts with an empty KiCad project and four mounting points.

## 1:19–1:33 · Choose the processor and sensor

*Point from the processor to the gyro clock input.*

An F405 reads rotation and acceleration from one chip. A separate controller drives the motors. Follow the clock from processor pin 21 to sensor pin 13.

## 1:33–1:47 · Assign the four motor outputs

*Follow MOTOR4 from the pin assignment to the native KiCad drawing.*

Codex assigns four timer outputs, one per motor. The fourth runs from processor pin 62 to solder pad TP4. Follow that name into the schematic.

## 1:47–2:01 · Turn the drawing into a board

*Follow the drawing into the mounted PCB outline.*

The schematic tells KiCad which pins connect. The footprint tells it where each pin will land. Codex gives the board four mounting holes that match the frame, then places the components inside them.

## 2:01–2:14 · Place the components

*Point to the two chip footprints, then to the fine connection lines.*

The processor sits near the center, with the motion sensor beside it. The solder pads stay accessible around the edges. Those fine lines show connections the board still needs.

## 2:14–2:30 · Route the four-layer board

*Point to the edge-clearance finding, then to the selected production layout.*

The router makes every connection. Two copper segments come too close to the edge. We measure 0.26 mm. We need 0.30. The production layout passes, with inner planes for ground and power.

## 2:30–2:45 · Route the fourth motor command

*On the board copy, follow the pointer from TP4 to U1.*

KiCad flags one open connection on MOTOR4. Start at TP4, the signal pad for the external ESC. Follow the copper toward processor pin 62.

## 2:45–3:01 · Verify the new route

*Wait for the trace to land, then for the KiCad results.*

The track lands on U1. Two segments of top-layer copper span 10.67 mm. Save the board and check again. Zero opens. Zero rule violations. The layout matches the schematic.

## 3:01–3:20 · Bring the board into the frame

*Point at the four mounting ears as the PCB enters the aircraft.*

All 26 devices come with the controller when we import its populated model. The four mounting holes line up. Look at the outer edges. A board can sit on every mount and still cut through the frame.

## 3:20–3:44 · Find the last collision

*Let the nose detail appear before reading the final gap.*

The first fit has six intersections. Four reliefs in the guard walls clear the overlap, but a nose post still sits too close. We asked for 0.500 mm. The gap is only 0.429. A scallop in that post takes it to 0.695 mm.

## 3:44–4:01 · Take the aircraft apart

*Let each group separate before naming the next.*

Follow the green board as the aircraft comes apart. The camera canopy lifts. The controller rises off four grommets. Below the frame, the removable carrier holds the speed controller and battery.

## 4:01–4:18 · Put the flight stack back

*Hold on the labeled stack, then follow the board down.*

The processor and motion sensor ride on the upper board. Motor power runs through the separate speed controller underneath. As the stack comes together, watch the green board settle onto the four mounts we just checked.

## 4:18–4:35 · Inspect what gets printed

*Follow the cutting plane through the seat and the guard.*

This section comes from the print mesh. Down low are the screw holes and wire exits. Higher up, guard walls surround the blade sweep. The frame, camera canopy and lower carrier each have a separate print file.

## 4:35–4:45 · Count the motor hardware

*Follow the fitted screw quantity to the motor pack.*

Four motors need twelve mounting screws. One motor pack supplies all twelve. The workbook counts the screws and names the pack.

## 4:45–5:03 · Source the motion sensor

*Match the distributor code C1850418 to U2 and the top-side placement.*

LCSC lists the TDK motion sensor under this order code. The board calls it U2. The placement file locates that same part on top, at zero degrees. Eleven order lines cover all 26 components.

## 5:03–5:13 · Open the shop files

*Follow the actual fabrication layers on screen.*

The board shop gets four copper layers, the board outline, and separate drill files for plated vias and the four unplated mounting holes.

## 5:13–5:23 · Locate the components

*Follow the processor and gyro between the two files.*

The bill of materials says what to buy. The placement file tells the assembler where each device goes and which way it faces.

## 5:23–5:33 · Read the quote

*Give the price and quantity a beat.*

Five populated boards came to $237.32. The estimate left freight and tax open.

## 5:33–5:43 · Catch the stack-up mismatch

*Point to thickness, then finish.*

We specified 0.80 mm and a gold finish. They quoted twice the thickness and leaded solder. We requested a correction.

## 5:43–6:00 · Open the finished aircraft design

*Land on the finished design as you invite the audience to bring their own brief.*

That’s the complete Lantern 65 design. A printable frame, a controller a board shop has quoted, and a parts list for the whole aircraft. You can bring your own hardware brief to Codex with Physical Engineering.
