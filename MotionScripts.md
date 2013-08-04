The motion file `motion_4096.bin` encodes various scripted movements into a fixed-size binary representation. This format was defined by Robotis, and many of the motions in this file came from Robotis.

The motion file is divided into _pages_. Pages may repeat a few times before forwarding playback to another page, or simply stopping the scripted playback.

Here's a directed graph showing the pages in the file:

![Motion file pages and their relationships](motion_4096.png)

Note that there's no constraint on pages having unique names, so their indices are shown in parenthesis.

These motions may be edited using the action editor program provided by Robotis.

We would probably benefit from moving away from this file format, as it's hard to diff and merge. An API is being added to support creation and manipulation of these files from code.
