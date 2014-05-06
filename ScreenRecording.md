# Using the Kazam GUI application

The _Kazam_ application makes screen recording very simple.

![Kazam Screenshot](kazaam-screenshot.png)

To install 

    sudo apt-get install kazam

# Using the command line

To start screen capture:

    avconv -f alsa -i pulse -f x11grab -r 60 -s 1920x1080 -i :0.0+0,0 -vcodec libx264 -pre:0 lossless_ultrafast -threads auto ~/Desktop/video.mkv

* To end the capture session, press ctrl-c

* To change the size of the recorded area, change `-s 1920x1080` to whatever your monitor is

* To change the framerate of the resulting video, change `-r 60` to something you prefer

* `-threads auto` will automatically assign however many threads it needs, change the auto to any number if you want to control how many cores are used

* Change the last term to specify the name and location of the output file

You may need to install the package:

    sudo apt-get install libav-tools

For more information, go [here](http://libav.org/avconv.html).
