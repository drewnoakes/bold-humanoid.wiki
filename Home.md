![Bold Hearts Logo](bold-hearts-logo-640x289.png)

This repo holds the code for the Bold Hearts agent in the RoboCup Humanoid Kid-Size League.

## Planning

We use [Trello](https://trello.com/boldhearts) for collaborative planning. If you cannot view the private board, ask on the [mailing list](https://groups.google.com/forum/?hl=en&fromgroups#!forum/boldhearts).

## Robots and Equipment

* [Robot Care](RobotCare) read this before touching any of the robot hardware
* [Robot Inventory](RobotInventory) information about each of the robots
* [Batteries](Batteries) information on what batteries we have, and their proper care and usage

## Software Development

* [Developer Linux Configuration](DeveloperLinuxConfiguration) for setting up your own build environment from scratch
* [Virtual Machine](VirtualMachine) a pre-packaged build environment (recommended)
* [Git Tips](Git) a reference for some useful version control commands
* [Debugging](Debugging) some common debugging techniques
* [KDevelop](KDevelop) some tips on using the KDevelop IDE

## Robot Linux Administration

* [Connecting to a robot](Connectivity)
* [Robot Linux Configuration](RobotLinuxConfiguration) explains operating environment configuration
* [Service](Service) running the `boldhumanoid` at boot time using Upstart
* [Packages](Packages) what Ubuntu packages are installed on each bot
* [Network Configuration](NetworkConfiguration)
* [Disk Space](DiskSpace) tips on freeing up disk space when needed
* [Un-bootable Darwin fix](Un-bootable Darwin fix) troubleshooting an unbootable Darwin
* [Audio](Audio) configuring the robot for sound

## Agent Administration

These documents explain how to interface with the `boldhumanoid` executable.

* [Agent Configuration](AgentConfiguration) static and dynamically modifiable parameters for the agent
* [Round Table](RoundTable) our remote debugging application
* [Physical Interface](PhysicalInterface) what the lights mean, and what the buttons do
* [Motion Scripts](MotionScripts) scripted movements, stored in JSON files

## Software Components and Architecture

* [Unit Tests](UnitTests) automated quality assurance and regression prevention
* [State Objects](StateObjects) immutable objects used to communicate state between the agent's components
* [Python Interface](PythonInterface)
* [libwebsockets](libwebsockets) a C library used for streaming data from the robot to _Round Table_

## Hardware

* [Changing Servos](ChangingServos) how to change the servos and assign an ID
* [IMU](IMU) the inertial measurement hardware
* [CM730 Protocol](CM730) the interface to the robot's sensors and actuators
* [Kinematics](Kinematics) dimensions, orientations and relative positions of body parts
* [Camera](Camera) information about the webcam used for vision

## Concepts

* [Reference Frames](ReferenceFrames)

## Competition

* [Game Checklist](GameChecklist)
* [Game Controller](GameController)

## Misc

* [Useful Links](Links) to miscellaneous relevant resources
* [Screen Recording](ScreenRecording) to use a screen capture to record the round table
