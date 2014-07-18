All hardware changes must be performed by two people, carefully checked and recorded in detail on this wiki page.


# Template

---

## yyyy-mm-dd — Robot (Both people's names)

* Detailed description of work performed
* Use bullet points if required

**Status:** Notes about the status of the robot after your changes





---

---

# Change Log

---

## 2014-07-12 — Dagonet (Drew)

* Attempted to downgrade firmware on motor using an old version of RoboPlus.
* Motor stopped spinning after this, but as soon as the software attempted to drive it, the LED started flashing.
* Put a new motor in it's place to get the robot working.

**Status:** Bot working again.

---

## 2014-06-27 — Dagonet (Dan & Masood)

* Pulled arm apart to expose the broken servo whose gears were stuck. Upon inspection there were teeth missing from the large gear, contributing to 'gear spinning'. This is the left shoulder roll joint (id 4)
* Inner servo gears replaced and inner dynamixel housing cleaned. The grease inside was metallic with traces of gear inside.
* The motor was then connected to via the USB2Dynamixel device and the firmware updated and calibrated.

**Status:** Bot is still under construction with the motor spinning in a wheel like mode. Other than behaviour, motor appears to be acting correctly. Firmware is thought to be too high a version as PID in the variable table has been rearranged. Firmware needs to be downgraded in order to complete this fix.

---

## 2014-05-29 — Nimue (Drew)

* Made working MX28 using gears of Nimue's stuck MX82 (ID15) and the motor of Oberon's old 'crunchy' head MX28.
* Discovered the crunch in the gears came from a slightly bent tooth in the largest gear (the one directly driving the output shaft). A tiny sliver of metal has been sheared off.
* Placed this working mongrel motor in Nimue's elbow (ID6) and used the good elbow motor in the foot (ID15).

**Status:** Nimue now fully assembled and working, though falling often. Needs stability tuning.

---

## 2014-05-26 — Nimue (Drew)

* Remove stuck right foot pitch motor (ID15) and examine.
* Disassemble to see where problem lies.
* Motor unit has frozen solid.
* Seems the motor within is replaceable and much cheaper than a new MX28.

**Status:** Foot still disassembled. Researching options as there are no unused spare motors here.

---

## 2014-03-24 — Oberon (Drew)

* Replaced head tilt servo (ID20) with a brand new one
* Reassembled torso

**Status:** Head tilt working again. No one around to verify this change, so will ask someone to do so at the next team meetup. Seems we finally have Oberon back on the team!

---

## 2014-03-23 — Oberon (Drew)

* Oberon has been completely unusable for a few months
* Taken bot home to connect to monitor there
* Complete reinstall of OS (13.10)
* Update guidelines on [robot linux configuration](RobotLinuxConfiguration)

**Status:** Operating system runs again. Able to SSH onto bot. However still disassembled, and the head tilt motor appears to be broken.

---

## 2014-03-22 — Gareth (Drew & Sander)

* Replaced hip joint (ID 12) after previous disassembly, assigned ID to new MX28 and updated [process for doing so](MX28) on the wiki with some more info and screenshots.
* Checked screws in the legs. All looked good.

**Status:**

* Took Gareth for a run around the field and he looks really good.
* His left arm roll joint is damaged and should be replaced at some point, however we are running low on replacement servos.
* Need to buy some replacement servos.

---

## 2014-02-19 — Gareth (Drew & Dan)

* ID 12 joint (left hip pitch) is jammed (stuck) in seated position.
* Disassembled hip to take out motor.
* Disassembled motor to investigate -- seems gears are fine but that the motor itself is jammed in position. Will have to damage the motor to investigate further, so stopped.
* Gears look good (though dirty) so may be used as spares in other motors perhaps.

**Status:** Motor disassembled on desk. Too late here to reassemble as I have to get back to London. Will research more about stuck MX28 motors.

---

## 2014-02-19 — Bors (Dan & Drew)

* Fixed direction of arms as they were put on 90 degrees incorrectly.
* Removed sheared screws with Dremel.
* Tightened arms screws as arm screws feel out during operation.

**Status:** Changes to bot are working.

---

## 2014-02-16 — Bors (Sander & Drew)

* Fix orientation of head tilt joint (20) as it was replaced in the wrong direction, and wired incorrectly
* Replace missing bolts in head
* Remove and reattach arms such that pitch is correctly centered at zero

**Status: ** Head tilt working correctly after testing; arms not able to get off due to bolts glued in, needs continued another time with better tools (hardened pliers)
