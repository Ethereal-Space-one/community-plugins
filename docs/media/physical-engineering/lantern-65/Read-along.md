# Lantern 65 · Presenter read-along

Play the **3:14 silent stage edition** from 0:00. Each time below is the start of a spoken passage. The stage and narrated editions use the same picture.

## 0:00 · The brief

This is a 65 mm quad. When we opened the project in Codex, the airframe directory was empty. We started with four motor shafts and the distance between them.

*Begin speaking as the finished quad appears.*

## 0:12 · Set the motor stations

We gave the Physical Engineering plugin three constraints. Opposite shafts sit 65 mm apart. The props are 31 mm across. And the frame has to carry a flight controller we had already designed in KiCad.

*Point from one shaft center to the opposite corner.*

## 0:28 · Build one motor seat

Watch one corner. Codex starts with the supplier’s motor drawing. Three screws sit on a 6.6 mm bolt circle. The center opening clears the shaft. That notch beside it gives the wires a way out.

*Let the seat fill the screen before naming its features.*

## 0:46 · Join the frame

Now pull back. Four tapered arms join the motor seats to a diamond around the controller. Three ribs tie each guard to its seat. Codex cuts the screw holes after joining the solids, so a rib can’t fill one back in.

*Follow one rib with your eye.*

## 1:01 · Reject the first guard

In the first export, a centered prop clears its guard by eight tenths of a millimeter. Give the motor axis half a millimeter of sideways movement, and just three tenths remain. That frame fails our clearance requirement.

*Leave a beat after “three tenths.”*

## 1:17 · Measure the revision

Codex widens the guards and raises the rim above the modeled blade sweep. We reopen the revised STEP and measure all four corners. Each has nine tenths of a millimeter left under the same offset. The motor spacing stays put.

*Let the second measured gap appear before reading it.*

## 1:34 · Price the change in grams

At the specified nylon density, the first bare frame weighs an estimated 6.6 grams. The final design comes in at eight. We’ll weigh the print.

*The value is the bare frame mass estimate.*

## 1:44 · Install the flight stack

With the guard geometry settled, look down the center. The camera drops into its cage. The controller sits on four mounts. The lower carrier comes away separately, so you can get to the electronics beneath the frame.

*Follow the carrier down as the view opens.*

## 1:59 · Resolve the board collision

Then the actual board catches something the rotor test missed. Its corners intersect the frame. Codex relieves the four walls. One nose post still sits too close. Trimming that post brings the measured gap to 0.695 mm.

*Wait for the nose detail before naming the final gap.*

## 2:15 · Inspect the controller

This four-layer board came from our earlier KiCad design. It connects an F405 processor to a gyro. Four control signals leave for a separate, purchased speed controller. Follow those routes in the copper.

*Watch the four motor traces separate.*

## 2:31 · Read the production mesh

This section comes from the exported print mesh. At the motor seats you can see the through holes. Higher up, only the guards cross the propeller plane. That’s the file the print shop gets.

*Allow the section to rise through the guards.*

## 2:44 · Reconcile purchasing

Four motors, twelve screws, one motor pack. The purchasing workbook records every fitted screw and shows that the manufacturer includes them with the motors.

*Pause on the included screw quantity.*

## 2:56 · Rebuild and hand off

We rebuilt the assembly from its editable source in a clean directory. The print meshes and purchasing workbook matched. The next tests need hardware. Weigh the printed frame, dry-fit the motors, and measure prop clearance on the assembled quad.

*Hold on the assembled aircraft for the last sentence.*
