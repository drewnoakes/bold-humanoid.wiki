# Robot Care

Our robots are expensive and require careful handling. Read this entire document before touching any of the robot hardware.

## Caution

The robot's motors are more powerful than you may think. When the robot is turned on, keep your hands clear of the arms and legs. They may start moving at any time. Always hold the robot by the strap at the back as this is safest for both you and the robot.

## Strain

Avoid leaving the robot for long periods in a pose that leaves strain on one or more motors. For example, the `standing-ready` pose has bent legs, resulting in the robot's full weight being placed on the two knee joints.

## Turning the robot on

Even if you are using the DC power cable, ensure a battery is connected. The cables are prone to falling out, which causes sudden reboots. This can cause issues in getting the robot to boot successfully again.

## Turning the robot off

The OS must be shut down before the robot may be powered off. This can be done by holding down the button on the front, beneath the left shoulder, for a few seconds. Alternatively if you're connected via SSH, issue:

    sudo halt

Ensure the robot is resting in a stable position or being held by the strap before turning off the power. Even if seated, the robot may still fall once the motors are disengaged.

Only once the forehead LED has turned off (it will blink for a while before doing so) may you power off the robot.

Finally, unplug the battery.

## See Also

* [Batteries](Batteries)
