# RoboPlus Release History

We generally only rely upon RoboPlus for MX28 firmware updates and MX28 recalibration after changing gear sets.

Links to download pages are provided. Where possible, use the alternate links to Google Drive for much faster downloads.

---

## Version 1.1.3.0 (July 8th, 2014)

[Download link](http://www.robotis.com/xe/1132559)

### Launcher

- User's Guide (Korean, English) updated

### Task

(Updates after v1.1.2.0)

- Chinese translation applied.
- Maximum number of lines increased (1200 -> 1500)
- Some item names changed
- New sensors support for CM-510 / CM-530 / CM-700
- Fixed bug for not being able to fix the ID when 'ID 200' is entered

### Manager

(Updates after v1.0.32.0)

- Firmware update for CM-200 / CM-5 / CM-510 / CM-530 / CM-700 / OpenCM9.04
- Fixed connection error for CM-530
- Fixed other minor bugs

### Wizard

(Updates after v.1.0.18.0)

- FSR firmware recovery function added
- DYNAMIXEL Pro (L42-10-S300-R) added
- Firmware update for XL-320 / MX series
- XL-320 firmware management function added when using OpenCM9.04
- Fixed error that occurred when; updating XL-320 firmware using OpenCM9.04, while the port is open
- Firmware update for OpenCM9.04 (v9)
- Bluetooth port can be used
- Multi-turn mode added for MX series
- Fixed bug for DYNAMIXEL Pro
- Fixed bug that occurred when searching for DYNAMIXEL

---

## Version 1.1.2.0 (April 8th, 2014)

[Download link](http://www.robotis.com/xe/1081885)

### Launcher
- RoboPlus User's Guide (Korean) updated
- Update function changed ('Check for updates' button added, updates only Launcher and User's Guide) 

### Task
- Supports OpenCM9.04 and XL-series Dynamixel
- 'Check for updates' function added
- Changed name for some sensors
- Fixed bug for copy and pasting old .tsk files
- Fixed error for crashing when automatically searching for port on certain circumstances
- Other minor bugs fixed

### Manager
- Supports OpenCM9.04
- 'Check for updates' function added
- Firmware update for CM-150 / CM-200 / CM-5 / CM-510 / CM-530 / CM-700
- Fixed error for crashing when automatically searching for port on certain circumstances

### Wizard
- 'Check for updates' function added
- Removed routine for checking movement when refreshing port list
- Firmware update for XL-320 (supports Dynamixel Protocol 2.0)
- Fixed error with MX-series baudrate
- Fixed error for crashing when automatically searching for port on certain circumstances
- Other minor bugs fixed

### Motion
- Supports MX-12W
- 'Check for updates' function added
- Fixed error for crashing when automatically searching for port on certain circumstances

---

## Version 1.1.1.0 (January 8th, 2014)

[Download link](http://www.robotis.com/xe/657775)
 
### Launcher
- Automatically installs USB CDC Driver when installing RoboPlus
- User's Guide (English) updated
- User's Guide (Korean) updated

### Task
- Fixed errors related to CM-200
- Partial name change in smart app item
- Fixed bug for DXL ID's being fixed at 0~30
- Fixed bug related to auto saved files
- Other minor bugs fixed  

### Manager
- Firmware update for CM-200

### Motion 
- Supports download for CM-200 
  
---

## Version 1.1.0.0 (December 16th, 2013)

[Download link](http://www.robotis.com/xe/652922)

### Launcher
- Online notice check function added
- "User's Guide" (Korean) updated
 
### Task
- Supports CM-150 / CM-200 controllers
- Supports R+ Smart App
- Changed the inner code syntax for ".tsk" file
- Partial change in user interface
- Minor bugs fixed
 
### Manager
- Supports firmware recovery for CM-150 / CM-200 (only supports firmware recovery)
- Firmware update for CM-530 (Fixes Bluetooth download error in R+ Motion)
- Fixed error for displaying characters (instead of numbers) on the COM port name (occurs on Bluetooth port)

---

## Version 1.0.33.0 (November 5th, 2013)

[Download link](http://www.robotis.com/xe/643606)
 
### Task 
- Bug fixed : joint offset ID value input is no longer limited at 23
- Bug fixed : file fragmentation for auto saved files
 
### Manager
- Supports XL-320
- Bug fixed : disconnection when controlling the Dynamixel in German, French, or Spanish.
 
### Wizard
- Supports XL-320
- MX-12W firmware added (updated during online update)
- Dynamixel Pro firmware update (updated during online update)
- Bug fixed: not being able to refresh or set values for DXL 2.0 control table (apart from Dynamixel Pro)

---

## Version 1.0.31.0 (July 1st, 2013)

[Download link](http://www.robotis.com/xe/614355)

### Task 
- Added "replace" function 
- Search function improved (complete word search à partial word search)
- Saves incomplete programs when Roboplus task shuts down unexpectedly
- Bug fixed: Unexpected shutdown upon loading automatically saved file 
- Bug fixed: Unexpected shutdown  

### Motion
- Bug fixed: Unexpected shutdown 

### Wizard
- Supports Dynamixel Pro (H42-20-S300-R, H54-100-S500-R, H54-200-S500-R, H54-200-B500-R)
- Improve stability during simultaneously updating the firmware of multiple servos.

---

## Version 1.0.29.0 (August 14th, 2012)

[Download link](http://www.robotis.com/xe/download_en/147552)

### Launcher
* Korean/English/Japanese RoboPlus User's Guide updated.
 
### Task
- Corrected motion deletion error during download of task file to the CM-530
- Added auto-save function for adnormal termination [saves as a file]
 
### Manager
- CM-5/CM-510/CM-530/CM-700 firmware update
- Corrected bug for French version check ("." and "," being mixed up)
- Corrected bug that deletes partial memory during download of a particular version for the CM-530 firmware.
- Stabilized advanced search function for DYNAMIXEL
 
### Wizard
- IR Arrary firmware updated

### CM-5/CM-510/CM-530/CM-700 firmware update info
- Decreased movement speed when using the GO command to move during motion editting [DX/RX/EX/MX series]
- Byte reading error in the Control Table for task.

---

## Version 1.0.30.0 (November 22nd, 2012)
 
[Download link](http://www.robotis.com/xe/160856)
 
### Task
- Control Table for Torque Control Mode added for MX series. [Address 70, 71, 73]
- Code added to correct deletion error when last letter of the COM port name is not a number
 
### Manager
- CM-5/CM-510/CM-530/CM-700 firmware update
- Control Table for Torque Control Mode added for MX series. [Address 70, 71, 73]
- Code added to correct deletion error when last letter of the COM port name is not a number
 
### Wizard
- Control Table for Torque Control Mode added for MX series. [Address 70, 71, 73]
- Self Calibration Function for MX-64 and MX-106 added.
- Fixed bug for online update checker
 
### CM-5/CM-510/CM-530/CM-700 firmware update info
- Fixed READ/WRITE error for control table for address over 60.

---

## Version 1.0.29.0 (August 14th, 2012)
 
[Download link](http://www.robotis.com/xe/147552)
 
### Launcher

* Korean/English/Japanese RoboPlus User's Guide updated.
 
### Task
- Corrected motion deletion error during download of task file to the CM-530
- Added auto-save function for adnormal termination [saves as a file]
 
### Manager
- CM-5/CM-510/CM-530/CM-700 firmware update
- Corrected bug for French version check ("." and "," being mixed up)
- Corrected bug that deletes partial memory during download of a particular version for the CM-530 firmware.
- Stabilized advanced search function for DYNAMIXEL
 
### Wizard
- IR Arrary firmware updated

### CM-5/CM-510/CM-530/CM-700 firmware update info
- Decreased movement speed when using the GO command to move during motion editting [DX/RX/EX/MX series]
- Byte reading error in the Control Table for task.

---

## Version 1.0.28.0 (April 27th, 2012)
 
 [Download link](http://www.robotis.com/xe/127595)
 
### Launcher

* Spanish/German/French are added.
 
### Task
- Revised Chinese translation
- Corrected for rule check error that can be made from .tsk files created before v.1.0.19.0 

### Manager
- CM-530 firmware update
- Corrected bug for repeated CM-530 firmware update notice.
- Revised max. speed for MX-series (114 -> 117 RPM), RPM mark in wheel mode is modified. 
- Processed exception created by ManagerFirmware.txt.tmp 
- Changed moving speed input method (Numbers inbetween 0~1023 were only available before when inputting by selecting the actuator group)  
 
### Wizard
- MX-28 / MX-64 / MX-106 firmware update
- Revised max moving speed of MX-series (114 -> 117 RPM), RPM mark in wheel mode is modified.
- Corrected typo of control table
- Changed moving speed input method (Numbers inbetween 0~1023 were only available before when inputting by selecting the actuator group) 
- Revised puch input control

---

## Version 1.0.27.0 (March 7th, 2012)
 
[Download link](http://www.robotis.com/xe/117592)
 
### Task
- Revised Chinese translation
 
### Manager
- CM-530 firmware update
- Revised Chinese translation
 
### Wizard
- IR-Array firmware update
- Added MX-28 Calibration function
- Corrected bug for online firmware update
- Revised Chinese translation
 
### Motion
- Revised Chinese translation

---

## Version 1.0.26.0 (January 31st, 2012)

[Download link](http://www.robotis.com/xe/110991)

### Wizard
- Firmware for MX-64 and MX-106 added.
- Firmware for MX-28 changed (P gain and D gain address switched)
- Restoration and update of MX series firmware
- Fixed auto window closing error during DXL search

### Task
- Added current measuring value for MX actuator
- When downloading .tsk file, it is recommended to check the controller firmware and update via Manager if it's outdated
- Address for MX actuators P gain and D gain swtiched
- File version upgraded from 2.04 to 2.05. (Auto fixes address in older version files)
- Fixed Compiler error during use of precision tire for the CM-530
- Fixed error for the CM-100A's IR sensor array's constant display

### Motion
- Fixed display of the resolution of the MX-64 and MX-106 showing at 1024
- Changed controller's min. version
 
### Manager
- Added process for MX-64 and MX-106
- Changed firmware for CM-5 / CM-510 / CM-530 / CM-700
- Fixed error for lanuage display issues
- Fixed error of controller connection when not in "Ready" status
- Fixed error during serial port elimination during movement

---

## Version 1.0.25.2 (December 26th, 2011)
 
[Download link](http://www.robotis.com/xe/104254)
 
### Task
- Fixed error of IR Sensor's 5th/6th/7th detection value error
- CM-530 external device : Fixed reversed speed display for servo motor's movement mode
- Fixed minor bug for com file
 
### Manager
- Fixed error of wrong controller image being displayed
- Fixed CM-530 firmware error (voltage bug & touch sensor bug)
- CM-530 external device : Fixed bug for device value
 
### Wizard
- Added AX-12A firmware

---

## Version 1.0.24.0 (December 19th, 2011)

[Download link](http://www.robotis.com/xe/103158)

### Overall
- Support for Bluetooth module
- Added Support for CM-530/IR-Array
 
### Manager
- Corrected bug for melody setting
- Firmware update for CM-5/CM-510/CM-700
 
### Wizard
- Correction problem that arise when controlling the broadcast ID with 2 byte
 
### Motion
- Corrected problem of changing resolution when saving .mtn file