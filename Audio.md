We use the robot's speaker to communicate with the robot handlers during matches, and for convenience during development.

# Levels

Use the `alsamixer` tool to adjust audio levels so that they resemble:

![AlsaMixer](alsamixer-settings.png)

Note that only the _Master_, _Surround_ and _Beep_ channels are un-muted. It seems that Darwin's chest speaker is wired to the surround channel. We don't use the microphones, so turn them off. Doing so may alleviate some of the interference we hear from wifi, etc.

_Keys:_

* left/right to change channel
* up/down to set levels
* M to toggle mute

# Testing

You can quickly check the audio level via the `speaker-test` utility, or alternatively use `espeak hello world` for text to speech synthesis.