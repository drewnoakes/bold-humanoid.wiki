# Dynamixel Wizard

Dynamixel Wizard is a tool bundled with [RoboPlus](RoboPlus).

It is useful for:

* determining a device's baud rate and ID
* changing values (such as baud, ID, etc)
* changing firmware versions
* recalibrating after disassembly, for example to replace gears
* experimenting with a device's control/data table to learn its function and capabilities

---

# Connecting

Set the switch at the side of the _USB2Dynamixel_ device to _TTL_. Plug the device into one port on the MX28, and plug the other port into the _SMPS2Dynamixel_ (DC power adapter.)

A red LED will light in the USB2Dynamixel.

In _Dynamixel Wizard_ select a COM port and click the _Open Port_ icon.

![Dynamixel Wizard Port Selection](dynamixel-wizard-port-selection.png)

On Drew's laptop, COM4, COM5 and COM6 are shown and only COM6 worked correctly.

If the port opens successfully, you will see the following screen:

![Dynamixel Wizard Device Search](dynamixel-wizard-device-search.png)

Click _Start searching_.

![Dynamixel Wizard Search Progress](dynamixel-wizard-device-search-progress.png)

Select the found device in the treeview.

![Dynamixel Wizard Device Table](dynamixel-wizard-device-table.png)

Disconnect from the MX28 by clicking the _Close Port_ icon.

---

## Included Firmware Versions

### AX, DX, EX series

RoboPlus | Wizard   | AX12A | AX12+ | AX12W | AX18A | AX18F | AXS1 | DX113 | DX117 | EX106 | EX106+
-------- | -------- | ----- | ----- | ----- | ----- | ----- | ---- | ----- | ----- | ----- | ------
1.0.24.0 | 1.0.8.0  | 24    | 24    | -     | 26    | 26    | 18   | 23    | 23    | 23    | 28    
1.0.25.2 | 1.0.9.0  | 24    | 24    | 27    | 26    | 26    | 18   | 23    | 23    | 23    | 28    
1.0.26.0 | 1.0.10.0 | 24    | -     | 27    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.27.0 | 1.0.11.0 | 24    | -     | 27    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.28.0 | 1.0.12.0 | 24    | -     | 27    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.29.0 | 1.0.13.0 | 24    | -     | 27    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.30.0 | 1.0.14.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.31.0 | 1.0.15.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.0.33.0 | 1.0.17.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.1.1.0  | 1.0.17.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.1.2.0  | 1.0.18.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    
1.1.3.0  | 1.0.19.0 | 24    | -     | 28    | 26    | -     | 18   | 23    | 23    | 23    | 28    

### MX, RX, XL series

RoboPlus | Wizard   | MX12W | MX28 | MX64 | MX106 | RX10 | RX24F | RX28 | RX64 | XL320 
-------- | -------- | ----- | ---- | ---- | ----- | ---- | ----- | ---- | ---- | ----- 
1.0.24.0 | 1.0.8.0  | -     | 29   | -    |       | 23   | 26    | 23   | 23   | -     
1.0.25.2 | 1.0.9.0  | -     | 29   | -    | -     | 23   | 26    | 23   | 23   | -     
1.0.26.0 | 1.0.10.0 | -     | 30   | 30   | 30    | 23   | 26    | 23   | 23   | -     
1.0.27.0 | 1.0.11.0 | -     | 30   | 30   | 30    | 23   | 26    | 23   | 23   | -     
1.0.28.0 | 1.0.12.0 | -     | 31   | 31   | 31    | 23   | 26    | 23   | 23   | -     
1.0.29.0 | 1.0.13.0 | -     | 31   | 31   | 31    | 23   | 26    | 23   | 23   | -     
1.0.30.0 | 1.0.14.0 | -     | 33   | 33   | 33    | 23   | 26    | 23   | 23   | -     
1.0.31.0 | 1.0.15.0 | -     | 33   | 33   | 33    | 23   | 26    | 23   | 23   | -     
1.0.33.0 | 1.0.17.0 | 34    | 33   | 33   | 33    | 23   | 26    | 23   | 23   | 24    
1.1.1.0  | 1.0.17.0 | 34    | 33   | 33   | 33    | 23   | 26    | 23   | 23   | 24    
1.1.2.0  | 1.0.18.0 | 34    | 33   | 33   | 33    | 23   | 26    | 23   | 23   | 26    
1.1.3.0  | 1.0.19.0 | 36    | 36   | 36   | 36    | 23   | 26    | 23   | 23   | 27    

### Dynamixel Pro series

RoboPlus | Wizard   | H42-20-S300-R | H54-100-S500-R | H54-200-S500-R | H54-200-B500-R | L420-10-S300-R
-------- | -------- | ------------- | -------------- | -------------- | -------------- | --------------
1.0.30.0 | 1.0.14.0 | -             | -              | -              | -              | -
1.0.31.0 | 1.0.15.0 | 17            | 17             | 17             | 17             | -
1.0.33.0 | 1.0.17.0 | 18            | 18             | 18             | 18             | -
1.1.1.0  | 1.0.17.0 | 18            | 18             | 18             | 18             | -
1.1.2.0  | 1.0.18.0 | 18            | 18             | 18             | 18             | -
1.1.3.0  | 1.0.19.0 | 18            | 18             | 18             | 18             | 19

### Miscellaneous devices

RoboPlus | Wizard   | IRArray | FSR 
-------- | -------- | ------- | --- 
1.0.24.0 | 1.0.8.0  | 16      | -   
1.0.25.2 | 1.0.9.0  | 16      | -   
1.0.26.0 | 1.0.10.0 | 16      | -   
1.0.27.0 | 1.0.11.0 | 17      | -   
1.0.28.0 | 1.0.12.0 | 17      | -   
1.0.29.0 | 1.0.13.0 | 18      | -   
1.0.30.0 | 1.0.14.0 | 18      | -   
1.0.31.0 | 1.0.15.0 | 18      | -   
1.0.33.0 | 1.0.17.0 | 18      | -   
1.1.1.0  | 1.0.17.0 | 18      | -   
1.1.2.0  | 1.0.18.0 | 18      | -   
1.1.3.0  | 1.0.19.0 | 18      | 17  

---

# Release Notes

### Version 1.0.19.0

* OpenCM9.04 Firmware updated. (ver 9)
* Fixed dynamixel search bug (too many unknown devices).
        
### Version 1.0.18.4 (unreleased?)

* DXL Pro(L42-10-S300-R) is added.
* When the port is open, XL-320 F/W Update issue fixed.
        
### Version 1.0.18.3 (unreleased?)

* FSR firmware recovery added.
        
### Version 1.0.18.2 (unreleased?)

* XL-320 firmware management (using OpenCM9.04) function added.
* Multi-turn mode added (MX-Series).
* XL-320 firmware is updated.
* MX-Series firmware is updated.
* Bluetooth port became available.

### Version 1.0.18.1 (unreleased?)

* Fixed DXL-Pro bug.

### Version 1.0.18.0

* Removed port check routine. (When the port list refreshed)
* XL-320 firmware is updated (support 2.0 protocol).
* Fixed MX baudrate issue.
* Fixed blocking issue (when port auto search).
* Fixed some minor bugs.

### Version 1.0.17.0

* MX-12W firmware added.
* XL-320 added.
* Dynamixel Pro (H42-20-S300-R, H54-100-S500-R, H54-200-S500-R, H54-200-B500-R) firmware updated.
* Dynamixel 2.0 refresh control table issue fixed.
* Dynamixel 2.0 write control table value issue fixed.

### Version 1.0.15.0

* Dynamixel Pro (H42-20-S300-R, H54-100-S500-R, H54-200-S500-R, H54-200-B500-R) added.
* Ready to support MX-12W.
* Enhanced stability firmware updates.

### Version 1.0.14.0

* MX-Series Torque Control Mode added.
* MX-64 / MX-106 Calibration function added.
* AX-12W / MX-28 / MX-64 / MX-106 firmware is updated.
* Firmware Online Update bug fixed.
* Remove non-numeric characters from the COM port name.

### Version 1.0.13.0

* IR-Array firmware is updated.
    
### Version 1.0.12.0

* French/German/Spanish language support.
* MX-28 / MX-64 / MX-106 firmware is updated.
* Group moving speed input control modified.
* Punch input control modified.
* When you change the MX Actuator's ID, version check error fixed.
* MX Actuator max moving speed modified (114 -> 117 RPM).

### Version 1.0.11.0

* MX-28 calibration function added.
* IR-Array firmware is updated.
* Firmware update check bug fixed.
* Chinese translation fixed.

### Version 1.0.10.0

* MX-64 / MX-106 is added.
* MX-28 firmware is updated.
* Modified to check the firmware version supported.
* MX-Actuator, P gain and D gain is replaced with each other's addresses.
* Stabilized the MX-Series firmware download and update.
* The problem that occur if you remove the port during the search is fixed.
* Handle the exception that occur when you exit the program during the search.
    
### Version 1.0.9.0

* Support AX-12W firmware.

### Version 1.0.8.0

* IR-Array added.
* 2 Byte value with broadcast id(254) bug fixed.
    
### Version 1.0.7.0

* MX-Series AngleLimit range bug fixed.
* MX-Series firmware download bug fixed.
    
### Version 1.0.6.0

* Support MX-28 Firmware

* Model name changed 
   * from RX-28M to MX-28
   * from AX-12+ to AX-12A
   * from AX-18F to AX-18A
* Return Level 0 and Unknown group can be selected.
* Return Level Group change bug fixed.
* Baudrate Group change bug fixed.
* When updated firmware, the icon will be changed properly.
* Fixed a Chinese translation errors.
    
### Version 1.0.5.0

* Support RX-28M, CM-730 (Does not support firmware update).
* Fix bug where sometimes Dynamixel search does not work.
* Error during search with dynamixel(s) with ID 250 or higher.
* Error when changing ID.
* Goal position in actuator group is always in wheel mode.    
    
### Version 1.0.4.0

* Support chinese.
* Support RX-28M.
* Fixed some incorrect expressions in english.
* Fixed the bug working incorrectly in group selection mode.
* Fixed some bugs.

### Version 1.0.3.0

* Fixed the bug that can not see property of dynamixel applied return level 0.
    
### Version 1.0.2.0

* Added Japanese language
* Auto save last search options
* Commnunication Error bit status display added.
* In wheel mode, EX Series Goal Position display changed
* AX-18F, RX-24F, EX-106+ Firmware updated.
* In Korean, Firmware recovery error fixed.
* Some exception bug fixed.
* Some English translation fixed.
* Dynamixel firmware update bug fixed.

### Version 1.0.1.0

* Shortcut button is added to help document.
* Some control page design changed.
* EX-106+ New firmware is released.
* ID List bug fixed.
* EX Series "Center" button bug fixed.
* Some exception bug fixed.

### Version 1.0.0.0

* First release