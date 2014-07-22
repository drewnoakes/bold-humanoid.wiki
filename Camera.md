The video camera is accessed via Video4Linux (v4l2.) It is a Logitech USB device available at path `/dev/video0` on the DARwIn-OP by default.

## Controls

The camera defines a set of controls which we set according to [configuration](Configuration). These controls affect the image exposure, colouration and so forth.

* `auto-wb` - auto white balance (0 = off, 1 = on)
* `wb-temp-k` - white balance/colour temperature (in Kelvin, 0 to 10000)
* `brightness` - black level (0 to 255)
* `contrast` - luma gain (0 to 255)
* `saturation` - chroma gain (0 to 255)
* `gain` - ISO sensitivity (0 to 255)
* `exposure-auto`
    * 0 = auto exposure time and iris apterture
    * 1 = manual
    * 2 = manual exposure, auto iris
    * 3 = auto exposure manual iris
* `exposure-auto-priority` - whether to dynamically adjust framerate in auto exposure mode (0 = off, 1 = on)
* `exposure-absolute` - exposure time in 1/10000 seconds, (0 to 10,000)
* `power-line-frequency` - filter for flicker caused by power line frequency (0 = off, 1 = 50Hz, 2 = 60Hz)
* `sharpness` - adjust camera sharpness filters (0 to 255)

The order of application of these control values is important due to interactions between controls. For example, `exposure-auto` must be set to `manual` before `exposure-absolute` can be set. The configuration setting `camera.settings.initialise-order` specifies this order.

## `v4l2-ctl` output

    $ sudo v4l2-ctl --all
    Driver Info (not using libv4l2):
            Driver name   : uvcvideo
            Card type     : UVC Camera (046d:080a)
            Bus info      : usb-0000:00:1d.7-8
            Driver version: 3.11.10
            Capabilities  : 0x84000001
                    Video Capture
                    Streaming
                    Device Capabilities
            Device Caps   : 0x04000001
                    Video Capture
                    Streaming
    Priority: 2
    Video input : 0 (Camera 1: ok)
    Format Video Capture:
            Width/Height  : 640/480
            Pixel Format  : 'YUYV'
            Field         : None
            Bytes per Line: 1280
            Size Image    : 614400
            Colorspace    : SRGB
    Crop Capability Video Capture:
            Bounds      : Left 0, Top 0, Width 640, Height 480
            Default     : Left 0, Top 0, Width 640, Height 480
            Pixel Aspect: 1/1
    Streaming Parameters Video Capture:
            Capabilities     : timeperframe
            Frames per second: 30.000 (30/1)
            Read buffers     : 0
                        brightness (int)    : min=0 max=255 step=1 default=128 value=128
                          contrast (int)    : min=0 max=255 step=1 default=32 value=32
                        saturation (int)    : min=0 max=255 step=1 default=28 value=32
    white_balance_temperature_auto (bool)   : default=1 value=0
                              gain (int)    : min=0 max=255 step=1 default=0 value=255
              power_line_frequency (menu)   : min=0 max=2 default=2 value=2
         white_balance_temperature (int)    : min=0 max=10000 step=10 default=4000 value=2000
                         sharpness (int)    : min=0 max=255 step=1 default=191 value=191
            backlight_compensation (int)    : min=0 max=1 step=1 default=1 value=0
                     exposure_auto (menu)   : min=0 max=3 default=3 value=1
                 exposure_absolute (int)    : min=1 max=10000 step=1 default=166 value=200
            exposure_auto_priority (bool)   : default=0 value=0
                      pan_absolute (int)    : min=-36000 max=36000 step=3600 default=0 value=0
                     tilt_absolute (int)    : min=-36000 max=36000 step=3600 default=0 value=0

## Connectors

The cable connector type that inserts into the Logitech camera is called a `jst sm05b-srss-tb(lf)(sn)` and appears to only be sold in bulk. (Buying singular is possible [here](http://www.cdiweb.com/ProductDetail/0--jst/187624/#.U873ad_Hm00)) Robotis do not sell these and when spoken to in person have no idea about what they are. In order to rebuild one of these cables, crimps are required of correct size and ideally all of the cable should be re-wrapped. This is not an easy process.

![Connector](http://media.digikey.com/photos/JST%20Photos/SM05B-SRSS-TB\(LF\)\(SN\).jpg)

Persons to speak about this type of issue would be the [BitBots](http://robocup.informatik.uni-hamburg.de/en/about-us/hamburg-bit-bots/) as they have plenty of experience in dealing with the Darwin hardware and have themselves replaced these cables.