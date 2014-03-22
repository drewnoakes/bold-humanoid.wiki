This [Robotis page](http://support.robotis.com/en/product/darwin-op/self-maintenance/replacing_dynamixel(s).htm) provides useful information on replacing MX28 Dynamixels.

---

## Bits

![Horn and bearing set](servo-horn-and-bearing.jpg)

---

## Physical Changes

Replace servo motors carefully. There are several places to get tripped up! Be sure to compare the configuration you are screwing together with another working robot, and get someone else to double-check your work before finishing.

Of particular importance is:

* Take the horn off carefully (speak to someone about how to do this.)
* Don't forget to re-insert the plastic washer. The smoothest side (assuming it may be slightly damaged from prior removal) should face against the metal edge of the horn, away from the plastic casing of the MX28.
* Be very careful to ensure the alignment of the horn is correct. Carefully position the markers to coincide.

![Horn alignment](servo-horn-alignment.jpg)

---

## DXL Monitor

Connect to the robot over ssh and go to the `dxl_monitor` folder.

    cd /darwin/Linux/project/dxl_monitor

Check if the program has been built using `ll` (look for the `dxl_monitor*` executable) and if it hasn't yet been built, run `make` to build it.

Start the Dynamixel monitor

    sudo ./dxl_monitor

You should see a screen like this:

![dxl_monitor screenshot](dxl-monitor-screenshot-01.png)

The prompt `[ID:200(SUB_BOARD)]` indicates that the selected device has ID 200, which in this case is the sub-board (the CM730).

The following commands are supported:

* `help` makes you a sandwich
* `id` to select a new device by ID
* `wr N V` writes value `V` into the table position `N` for the currently selected device (occurs immediately.) See below for a table of values.
* `scan` rescan and display the status list shown in the above screenshot
* `exit` exit the `dxl_monitor` program
* `reset` / `reset all` writes sensible default values into some of the device's EEPROM table addresses (see `cmd_process.cpp:275` for details)

The addresses to which values may be written by the `wr` command are [described here](http://support.robotis.com/en/product/dynamixel/rx_series/mx-28.htm), though the most common addresses are:

* 3 - ID of Dynamixel
* 4 - Baud Rate of Dynamixel (see [here](http://support.robotis.com/en/product/dynamixel/rx_series/mx-28.htm#Actuator_Address_04) for encoded values)

---

## Assigning a new ID

In this example, we're replacing the left hip pitch servo, which has ID 12. The following instructions assume that the new MX28 has the factory-assigned ID of 1, and that this ID is already taken by another joint (the right shoulder pitch joint.) Therefore, there is a conflict that must be resolved. This example also assumes the MX28 uses the factory default baud rate of 57600.

Run `scan` to see the status again. You should see something like this:

![dxl_monitor screenshot](dxl-monitor-screenshot-01.png)

ID 12 is not found, hence showing `FAIL`. In fact, the new servo is not detected at all currently as it is responding to a different baud rate (57,600, where we use 1,000,000 normally.)

To resolve these conflicts, first change the ID of servo 1 to an unused value. We use 39 in this example.

    id 1
    wr 3 39

When writing, ensure you see the message `Writing successful!`.

Re-scan and check that there is now an "unknown" servo with ID 39 (or whichever number you used)

    scan

You should see:

![dxl_monitor screenshot](dxl-monitor-screenshot-02.png)

Both ID 1 and the original failed ID should now show `FAIL`.

Select the sub-board again, and change the baud rate in use to the factory default value (`34` which is 57,600):

    id 200
    wr 4 34
    scan

ID 1 should be the only servo with ok next to it:

![dxl_monitor screenshot](dxl-monitor-screenshot-03.png)

Now, change the new MX28's baud rate to the default rate of the board (`1` which is 1,000,000):

    id 1
    wr 4 1

Change the sub-board's baud rate back to the default as well:

    id 200
    wr 4 1

Set the new servo's ID to the correct value (in this case `12` for the left hip pitch):

    id 1
    wr 3 12   <-- substitute for the correct value

Set the actual ID 1 servo (which we moved to 39) back to it's correct ID:

    id 39
    wr 3 1

Double check all servos say ok

    scan

![dxl_monitor screenshot](dxl-monitor-screenshot-04.png)

    reset all
    exit

If all went well you now have a fully working robot!

---

## Firmware Update

You may need to update the firmware of the servos, you can do this with.

    cd /darwin/Linux/project/firmware_installer
    sudo ./firmware_installer

note: you may need to make the install; make