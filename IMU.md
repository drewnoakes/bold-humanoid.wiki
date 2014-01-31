# IMU - Inertial Measurement

The DARwIn-OP's subcontroller (CM730) houses both a gyroscope and an accelerometer.

They are located 10mm from the central vertical axis of the torso, as shown.

![IMU component positions](cm-730-imu-positions.png)

# Axes

The accelerometer and gyroscope report data using different axes orientations to the agent frame we use:

![Agent Frame](agent-frame.png)

Our software converts these axes into our own axes for convenience and consistency.

## Accelerometer

The accelerometer's axes are configured as shown:

![Accelerometer axes](cm-730-imu-acc-axes.png)

## Gyroscope

The gyroscope's axes are configured as shown:

![Gyroscope axes](cm-730-imu-gyro-axes.png)

