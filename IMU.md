# IMU - Inertial Measurement

The DARwIn-OP's subcontroller (CM730) houses both a gyroscope and an accelerometer.

They are located 10mm from the central vertical axis of the torso, as shown below.

Note that in the following images, the PCB appears to be rotated incorrectly (the three buttons at the top are actually at the back.) However, the axes shown for acc/gyro orientations match those observed empirically. Consider the agent facing up the page, along the y-axis.

![IMU component positions](cm-730-imu-positions.png)

# Axes

The accelerometer and gyroscope report data using different axes orientations to the agent frame we use:

![Agent Frame](agent-frame.png)

Our software converts these axes into our own axes for convenience and consistency.

## Accelerometer

The accelerometer's axes are configured as shown:

![Accelerometer axes](cm-730-imu-acc-axes.png)

These are re-mapped to the agent frame axes in the `CM730Snapshot` constructor such that:

* X' = -X
* Y' = -Y
* Z' = Z

## Gyroscope

The gyroscope's axes are configured as shown. Beware the inconsistent handedness of these axes!

![Gyroscope axes](cm-730-imu-gyro-axes.png)

These are re-mapped to the agent frame axes in the `CM730Snapshot` constructor such that:

* X' = -Y
* Y' = X
* Z' = Z

