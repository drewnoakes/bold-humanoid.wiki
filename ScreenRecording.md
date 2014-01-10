To capture the screen of a Linux system to analyse at a later date, its more convenient than making an extension to save the data to the disk as its a single command to run.

You need to install:

      libavcodec-extra-53
      ffmpeg
**(may not need more, will confirm when on a different machine)**

Then to start screen capture:

      avconv -f alsa -i pulse -f x11grab -r 60 -s 1920x1080 -i :0.0+0,0 -vcodec libx264 -pre:0 lossless_ultrafast -threads auto ~/Desktop/video.mkv

* To end the capture session, press ctrl-c

* To change the size of the recorded area, change '-s 1920x1080' to whatever your monitor is

* To change the framerate of the resulting video, change '-r 60' to something you prefer

* '-threads auto' will automatically assign however many threads it needs, change the auto to any number if you want to control how many cores are used

* Change the last line to change the name and location of the output file

For more options, go [here](http://libav.org/avconv.html)