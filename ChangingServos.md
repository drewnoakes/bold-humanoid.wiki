* take the old servo out
* replace it with the new servo
* connect to the robot over ssh
* go to the dxl_monitor folder
```
    cd /darwin/Linux/project/dxl_monitor/
```

* start the Dynamixel monitor
```
    sudo ./dxl_monitor
```
  note: you may need to make the install; make
* copy the ID of servo 1 to another ID from 21 - 199, I use 39
```
    id 1
    wr 3 39
```
* go back to the sub_board
```
    id 200
```
* check that there is another "unknown" servo added to position 39 (or whichever number you used)
```
    scan
```
  note: both ID 1 and the original failed ID should now say failed

* change the baud rate of the board to find the servo
```
    wr 4 34
```
* ID 1 should be the only servo with ok next to it, change its baud rate to the default rate of the board
```
    id 1
    wr 4 1
```
* return to the sub_board and go back to the default baud rate
```
    id 200
    wr 4 1
```
* now copy the servo ID to the original failed one
```
    id 1
    wr 3 "ID no. of the original failed servo"
```
* return to the sub_board and check the failed servo now works
```
    id 200
    scan
```
* now copy the servo with ID 39 (or your custom number) back to ID 1
```
    id 39
    wr 3 1
```
* double check all servos say ok
```
    id 200
    scan
```
* reset and reboot the robot
```
    reset all
    exit
    sudo shutdown -r now
```
If all went well you now have a fully working robot!

This website is useful for more information on what you are meant to be seeing: support.robotis.com/en/product/darwin-op/self-maintenance/replacing_dynamixel(s).htm

You may need to update the firmware of the servos, you can do this with
```
    cd /darwin/Linux/project/firmware_installer
    sudo ./firmware_installer
```
note: you may need to make the install; make