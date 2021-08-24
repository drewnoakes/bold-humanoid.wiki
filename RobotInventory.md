# Names

|-|Full Name|DNS Names|IP Address|Serial No|
|-|-|-|-|-|
|Nimue  |Nimue, Lady of the lake                |darwin1.local, nimue  |192.168.*.1|SNPR130354|
|Gareth |Sir Gareth Goodhands                   |darwin2.local, gareth |192.168.*.2|SNPR130352|
|Oberon |Sir Oberon, King of Shadows and Fairies|darwin3.local, oberon |192.168.*.3|SNPR130358|
|Bors   |Sir Bors the Younger                   |darwin4.local, bors   |192.168.*.4|SNPR130356|
|Dagonet|Sir Dagonet, the Court Jester          |darwin5.local, dagonet|192.168.*.5|SNPR130355|
|Ywain  |Sir Ywain the Adventurous/Bastard      |darwin6.local, ywain  |192.168.*.6|SNPR130353|
|Tor    |Sir Tor, Son of Ars                    |darwin7.local, tor    |192.168.*.7|SNPR130357|

# Status

|-|Ubuntu Server|Kernel|[Packages](Packages)|
|-|-|-|-|
|Nimue  |13.10|3.11.0-19-generic|[[robot-details/darwin1.txt|packages]]|
|Gareth |13.10|3.11.0-24-generic|[[robot-details/darwin2.txt|packages]]|
|Oberon |13.10|3.11.0-24-generic|[[robot-details/darwin3.txt|packages]]|
|Bors   |13.10|3.11.0-24-generic|[[robot-details/darwin4.txt|packages]]|
|Dagonet|13.10|3.11.0-24-generic|[[robot-details/darwin5.txt|packages]]|
|Ywain  |13.10|3.11.0-15-generic|[[robot-details/darwin6.txt|packages]]|
|Tor    |13.10|3.11.0-24-generic|[[robot-details/darwin7.txt|packages]]|

**NOTE** There appears to be a problem with our agent running on Ubuntu 14.04. Hold off on upgrading other agents until this is resolved.

# General Notes

* Ubuntu Server 14.04 causes [[http://www.robotsource.org/bs/bd.php?bt=forum_Darwin&bt_id=847|problems]] with CM730 communication, so do not upgrade until resolved
* USB shield removed from darwin1->7
* Motherboard screws fastened using loctite on darwin1->7

# Firmware Versions

|-|CM730 Firmware Version|MX28 Firmware Version|Notes|
|-|-|-|-|
|Nimue  |19|31||
|Gareth |19|31||
|Oberon |19|31||
|Bors   |19|30|Joints 17 & 19 have v31|
|Dagonet|19|31|Joint 4 has v36|
|Ywain  |19|31||
|Tor    |19|31|Joint 17 has v30|

# Bot MX28 Issues

|Bot    |Hardware           |Problem                            |Severity |Date Noticed |Noted By  |
|-|-|-|-|-|-|
|Nimue  |Left Shoulder Roll |Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Nimue  |Right Shoulder Roll|Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Nimue  |Left Hip Pitch     |Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Nimue  |Right Hip Pitch    |Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Gareth |Left Shoulder Roll |Does not move                      |High     |2014-07-14   |Dan&Masood|
|Gareth |Right Shoulder Roll|Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Oberon |Left Shoulder Roll |Crunches when in downwards position|Low      |2014-07-14   |Dan&Masood|
|Oberon |Right Shoulder Roll|Crunches when in downwards position|Medium   |2014-07-14   |Dan&Masood|
|Bors   |Left Shoulder Roll |Crunches when in downward position |Medium   |2014-07-14   |Dan&Masood|
|Bors   |Right Shoulder Roll|Crunches when in downward position |Medium   |2014-07-14   |Dan&Masood|
|Dagonet|Left Shoulder Roll |Does not move                      |High     |2014-07-14   |Dan&Masood|
|Dagonet|Right Shoulder Roll|Does not move                      |High     |2014-07-14   |Dan&Masood|
|Dagonet|Left Shoulder Roll |Version 36                         |High     |2014-07-14   |Dan&Masood|
|Ywain  |Left Shoulder Roll |Does not move                      |High     |2014-07-14   |Dan&Masood|
|Ywain  |Right Shoulder Roll|Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|
|Tor    |Left Shoulder Roll |Crunches when in downward position |Medium   |2014-07-14   |Dan&Masood|
|Tor    |Left Shoulder Roll |Crunches when in downward position |Low      |2014-07-14   |Dan&Masood|

# Other Bot Issues

|Bot    |Hardware           |Problem                            |Severity |Date Noticed |Noted By  |
|-|-|-|-|-|-|
|Bors	|Camera Cable	|Occasionally disconnects losing `video0`	|High		|2014-11-08	|Dan			|

# Per-robot Notes

## Nimue

## Gareth

* Right shoulder roll servo has a position at which it may become stuck

## Oberon

* Crunchy right shoulder roll joint
* Fresh 13.10 install (2014-03-24), which differs from other agents that were upgraded incrementally from the default Robotis image
* Possible issues with wifi (unsure, learning more)

## Bors

* Camera cable sometimes disconnects when head turned to full extent, causing crash. Seems that the process can restart successfully though. The error message seen is:

    [Camera::capture] Error dequeueing buffer: No such device (19)

* Sometimes wifi device not found. Together with previous issue may point to faulty USB bus

## Ywain


## Dagonet

* Arm has been disassembled and needs repair. Shoulder pitch joint needs recalibration.

## Tor

* Seems to fall over a lot more than other robots -- check the work done during a foot motor replacement for errors

---

# Change Log

All hardware changes must be performed by two people, carefully checked and recorded in the [[HardwareChangeLog|Hardware Change Log]].
