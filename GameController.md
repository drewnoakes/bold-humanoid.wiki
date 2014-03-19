The _Game Controller_ is an application that communicates game state to agents.

Status messages may also be sent from the agents to the game controller, helping
show network problems and support manual penalisation and unpenalisation.

In the Kid Size League, we have tended to use modified versions of the SPL game
controller.

## Installation

As of 2014, we use the version from the FUmanoids [GitHub repository](https://github.com/fumanoids/GameController/).

From the parent directory you wish to install to:

    git clone git@github.com:fumanoids/GameController.git game-controller
    cd game-controller
    ant

This uses Apache Ant to perform the Java build. The package is called `ant` and
may be installed via `apt-get`.

## Running

If the build was successful, you can run it:

    cd build/jar
    java -jar GameController.jar --league hl_kid --broadcast 192.168.0.255

The game controller should appear:

![Game Controller launch screen](game-controller-2014-launch-screen.png)

Select the two teams, and note the team number. In the above screenshot, we are
team number three. Our agents must be correctly [configured](AgentConfiguration)
with this number. When the agent first starts, it announces its team number. Be
sure this matches, otherwise the agent will ignore messages from the game
controller.

You will have to choose a match type (Normal or Knock-Out) before continuing.

![Game Controller main screen](game-controller-2014-main-screen.png)

## Debugging

If the agent does not respond to the game controller, check the following items:

* The subnet being broadcast on (192.168.0.x in the above command line) matches
  the subnet that the robots have assigned IP addresses in. During competitions,
  this will be decided by the local organisers.

* Verify that the team number (as in the `config/hl_kid/teams.cfg` file, and in
  the start screen) matches the configured team number of the agent.

* Check the log output. If messages are being ignored, there will be an entry
  in the logs explaining why.

## Hints

You can see the agent's view of the game state in [Round Table](Round Table).
