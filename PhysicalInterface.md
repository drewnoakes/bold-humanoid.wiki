Once running, the robot provides a basic physical interface for simple control and feedback.

![Robot back plate](back-plate.jpg)

# LEDs

As shown, left-to-right:

* _Green_
* _Orange_ 
* _Red_ the ball is seen
* _Blue_ a message was received from the game controller
* _Green_ 
* _Multi_ The colour of the forehead LED (see below)
* _Multi_ The colour of the eye LEDs (see below)

#### Forehead/Eye LEDs

The forehead shows the agent's current play mode:

* _White_ paused -- eyes will be white too
* _Blue_ ready
* _Yellow_ set
* _Red_ penalized
* _Green_ playing

# Buttons

Three buttons exist. Left-to-right:

* Cycle game mode (set, penalised, playing, ...)
* Pause/unpause
* Reset physical controller <-- _CURRENTLY REQUIRES RESTARTING BOLDHUMANOID PROCESS_

It is possible to stop the `boldhumanoid` process and even the `boldhumanoid` service via these buttons.

Hold down the left and middle buttons:

* _for 3 seconds_, to stop the agent's process gracefully. The eyes will start flashing wildly when they have been help for long enough. Let go, and the process will exit. If hosted as a [service](Service) it will be automatically restarted.
* _for 6 seconds_, to stop the agent's service. Restarting the service again will require rebooting the robot, or connecting via SSH and starting it manually.