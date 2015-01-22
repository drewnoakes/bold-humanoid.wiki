![Bold Hearts Logo](bold-hearts-logo-640x289.png)

This repo holds the code for the Bold Hearts agent in the RoboCup Humanoid Kid-Size League.

## Planning

We use [Trello](https://trello.com/boldhearts) for collaborative planning. If you cannot view the private board, ask on the [mailing list](https://groups.google.com/forum/?hl=en&fromgroups#!forum/boldhearts-all).

## Robots and Equipment

* [Robot Care](RobotCare) read this before touching any of the robot hardware
* [Robot Inventory](RobotInventory) information about each of the robots
* [Batteries](Batteries) information on what batteries we have, and their proper care and usage
* [Transformers](Transformers) used for charging batteries and running robots on DC power

## Software Development

* [Developer Linux Configuration](DeveloperLinuxConfiguration) for setting up your own build environment from scratch
* [Virtual Machine](VirtualMachine) a pre-packaged build environment (recommended)
* [Git Tips](Git) a reference for some useful version control commands
* [Debugging](Debugging) some common debugging techniques
* [KDevelop](KDevelop) some tips on using the KDevelop IDE

## System Administration

* [Connecting to a robot](Connectivity)
* [Robot Linux Configuration](RobotLinuxConfiguration) explains operating environment configuration
* [Service](Service) running the `boldhumanoid` at boot time using Upstart
* [Packages](Packages) what Ubuntu packages are installed on each bot
* [Network Configuration](NetworkConfiguration)
* [Disk Space](DiskSpace) tips on freeing up disk space when needed
* [Un-bootable Darwin fix](Un-bootable Darwin fix) troubleshooting an unbootable Darwin
* [Slow Boot Debugging](SlowBootDebugging) for when the startup time of a robot seems excessively long
* [Audio](Audio) configuring the robot for sound
* [Linux Package Recovery](LinuxPackageRecovery) for repairing corrupted Linux packages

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

* [Change Log](HardwareChangeLog) all hardware modifications and repairs must be recorded here
* [CPU](CPU) information about the robots' CPUs
* [CM730](CM730) the interface to the robot's sensors and actuators
* [MX28](MX28) information about the servo motors, such as how to change them and assign IDs
* [IMU](IMU) the inertial measurement hardware
* [Kinematics](Kinematics) dimensions, orientations and relative positions of body parts
* [Camera](Camera) information about the webcam used for vision
* [Router](Router) details on router setup
* [RoboPlus](RoboPlus) and [Dynamixel Wizard](DynamixelWizard) are tools for working with Dynamixel devices

## Concepts

* [Reference Frames](ReferenceFrames)

## Competition

* [Game Checklist](GameChecklist)
* [Game Controller](GameController)

## Misc

* [Useful Links](Links) to miscellaneous relevant resources
* [Screen Recording](ScreenRecording) to use a screen capture to record the round table
* [Linux Video Editing](VideoEditing) notes on the editing of video footage