# Round Table

![Round Table screenshot](round-table-header.png)

_Round Table_ is our web-based diagnostics and real-time telemetry and debugging tool. It connects to the boldhumanoid process via WebSockets.

## Viewing the web page

You can serve the page directly from the robot. There are two ways to do this:

1. Via nginx (fast): `http://robotname`
2. Via the libwebsockets server (slow): `http://robotname:8080`

For information on installing `nginx`, see [Robot Linux Configuration](RobotLinuxConfiguration).

## Features

Round Table is a modular web application. During its use, you will enable and disable individual modules as needed for the task at hand.

Modules are listed at the top of the application:

![Round Table screenshot](round-table-modules.png)

### Camera

This module shows the camera feed, and allows controlling many variables from the vision system.

![Round Table screenshot](round-table-module-camera.png)

### Think Timing

This module shows how much time is being spent on each step within the _think loop_. An equivalent Round Table module exists for the _motion loop_ as well.

![Round Table screenshot](round-table-module-think-timing.png)

### Hardware

This module shows the history of battery level and temperatures by joint.

![Round Table screenshot](round-table-module-hardware.png)

### State Dump

This module shows the raw JSON data sent from the robot. This can be quite useful.

![Round Table screenshot](round-table-module-state-dump.png)

### 3D

This module shows a 3D scene of the robot's world view.

![Round Table screenshot](round-table-module-3d.png)

### Motion Scripts

This module shows all available motion scripts, and allows them to be executed.

![Round Table screenshot](round-table-module-motion-scripts.png)

### Trajectories

This module shows the paths taken through joint space over time by the twenty motors in the robot.

![Round Table screenshot](round-table-module-trajectory.png)

----

## Development

When working on the Round Table code, it can be convenient to host the site locally (using something like `http-server`) and have the page connect to a specific robot. You can specify the target in the URL:

    http://localhost:8080/?host=tor

However it is faster and more reliable to use Round Table on the robot directly, via `nginx`.

    http://tor

---

## Drawbridge

During matches we cannot connect to bots via TCP (and therefore not via WebSockets.) However we are allowed to receive UDP packets from robots to our laptops.

Therefore we have a bridging application called _Drawbridge_ which listens for our team's UDP messages, then relays them to the browser via WebSockets.

To use it, run it locally.

    make drawbridge
    ./drawbridge

Leave it running, then open Round Table. For example:

    http://localhost/?forceload#drawbridge

During development you can just use Round Table as usual (connecting to a bot) and so long as `drawbridge` is running on your local machine, the Drawbridge module will load correctly.