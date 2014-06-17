# IMU - Inertial Measurement

The DARwIn-OP's subcontroller [CM730](CM730) houses both a gyroscope and an accelerometer.

They are located 10mm from the central vertical axis of the torso, as shown below.

Note that in the following images, the PCB appears to be rotated incorrectly (the three buttons at the top are actually at the back.) However, the axes shown for acc/gyro orientations match those observed empirically. Consider the agent facing up the page, along the y-axis.

![IMU component positions](cm-730-imu-positions.png)

---

# Agent Frame

Recall that the agent frame's axes are arranged as shown, with the Z axis pointing upwards:

![Agent Frame](agent-frame.png)

---

# Accelerometer

The [CM730](CM730) hosts an accelerometer from which we sample measurements every 8ms (125Hz.)

The accelerometer's axes are configured as shown:

![Accelerometer axes](cm-730-imu-acc-axes.png)

This image shows the Z axis pointing down, however this is not quite the case, even though gravity is a downward force, its effect is represented by an inverse, upward vector.

Accelerometer data is available in `CM730Snapshot` (via `HardwareState`) in both raw (0 - 4096) and in Gs.

Accelerometers effectively report the force on an internal mass relative to their housing. When level and at rest, this force is upwards (the housing pulls the mass upwards). Likewise, if the bot is lying on its front, then the accelerometer vector due to gravity points upwards through its back.

Interestingly, an accelerometer in free fall gives an output of zero acceleration as both the housing and the inner mass are accelerating together, so no difference is measured.

More information:

* [Principle of operation of an accelerometer](http://users.ecs.soton.ac.uk/mk1/2prin.pdf)
* [Accelerometer (Analog Devices ADXL50)](https://ccrma.stanford.edu/CCRMA/Courses/252/sensors/node9.html)

---
# Gyroscope

The gyroscope's axes are configured as shown. Beware the inconsistent handedness of these axes!

![Gyroscope axes](cm-730-imu-gyro-axes.png)

These are re-mapped to the agent frame axes in the `CM730Snapshot` constructor such that:

* X' = -Y
* Y' = X
* Z' = Z

