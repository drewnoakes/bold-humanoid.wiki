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

## Assigning a new ID

Connect to the robot over ssh.
Go to the `dxl_monitor` folder.

    cd /darwin/Linux/project/dxl_monitor

Check if the program has been built using `ll` (look for the `dxl_monitor*` executable) and if it hasn't yet been built, run `make` to build it.

Start the Dynamixel monitor

    sudo ./dxl_monitor

You should see a screen like this:

![dxl_monitor screenshot](dxl-monitor-screenshot-01.png)

Copy the ID of servo 1 to another ID from 21 - 199, I use 39

    id 1
    wr 3 39

Go back to the sub_board

    id 200

Check that there is another "unknown" servo added to position 39 (or whichever number you used)

    scan

note: both ID 1 and the original failed ID should now say failed

Change the baud rate of the board to find the servo

    wr 4 34

ID 1 should be the only servo with ok next to it, change its baud rate to the default rate of the board

    id 1
    wr 4 1

Return to the sub_board and go back to the default baud rate

    id 200
    wr 4 1

Now copy the servo ID to the original failed one

    id 1
    wr 3 "ID no. of the original failed servo"

Return to the sub_board and check the failed servo now works

    id 200
    scan

Now copy the servo with ID 39 (or your custom number) back to ID 1

    id 39
    wr 3 1

Double check all servos say ok

    id 200
    scan

Reset and reboot the robot

    reset all
    exit
    sudo shutdown -r now

If all went well you now have a fully working robot!

---

## Firmware Update

You may need to update the firmware of the servos, you can do this with.

    cd /darwin/Linux/project/firmware_installer
    sudo ./firmware_installer

note: you may need to make the install; make