# Colour Calibration

For the robot to reliably recognize everything, its vision must be calibrated correctly. The whole vision pipeline depends on an initial stage in which all pixels are labelled using a lookup table. This table is build up using simple lower and upper thresholds in Hue-Saturation-Value space. Colour calibration is the process of setting these thresholds.

**Note that currently threshold set through Round Table are not persistent: if the process crashes/gets restarted/the robot reboots, all ranges are reset, unless they are put into a configuration file. See below.**

## Teacher

We created a point-and-click training tool in Round Table to help with colour calibration. It is under the 'Camera' tab.

![Screen Shot 2015-02-25 at 21.33.44.png](https://bitbucket.org/repo/ReKxga/images/1868989746-Screen%20Shot%202015-02-25%20at%2021.33.44.png)

With the camera tab open:

1. Select the 'Teacher' mode. You will see the current camera in RGB colour space, and the teacher controls appear underneath the camera feed.
2. Select which colour class you want to train.

![Screen Shot 2015-02-25 at 21.34.08.png](https://bitbucket.org/repo/ReKxga/images/3600655250-Screen%20Shot%202015-02-25%20at%2021.34.08.png)

Next:

1. Click the 'Snap Image' button. This stops the camera feed, showing the last captured frame. This is the image you will use for training. A thick red border is shown around the image to signify you started training. Click 'Snap Image' again to get out of training mode and restart the live camera feed.
2. Click somewhere in an area of the image that is of the class that you are training, while holding the 'meta' key. On OSX this is the `Cmd` button, on a PC it is probably `Alt`, otherwise `Ctrl`. Let me know when somebody finds out. Here I meta-clicked in the lower part of the field. This will perform a flood fill from the point you clicked, until it hits an edge. The 'max flood diff' setting determines how aggressively it fills: it stops when the distance in HSV space between two neighbouring pixels is higher than this value. So increase it to select more, decrease if it selects too much. If you enable 'fixed range', it compares pixels to the one you clicked on, rather than to neighbouring pixels.
3. At the bottom you will see 3 pairs of ranges, one for each channel of the HSV colour space. The upper range of a pair shows the current range used to build the lookup table, the lower shows the range of area selected in the previous step. The black lines show the mean value of the selected pixels, plus and minus x standard deviations (sigmas). Here, x is determined by the 'sigma range setting'.
4. Next, select which train mode to use: 'Replace' replaces the whole range with that of the selected area, i.e. resetting the lookup table. 'Expand' takes the union of the current range and the selected range. With the 'use range' setting you can choose to use the whole selected range, or the +/- x sigma range. N.B. that when taking the sigma range, it actually takes the intersection of the whole selected range and the x sigma range, so it ignores where the x sigma range goes outside of the selected range.
5. Once everything is set, click 'Train' to train the range and regenerate the lookup table. This may take quite a while on the robot, especially when large areas are selected. When it is finished you should see the ranges at the bottom updated to reflect the training.

## Manual Calibration

