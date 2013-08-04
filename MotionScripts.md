The motion file `motion_4096.bin` encodes various scripted movements into a fixed-size binary representation. This format was defined by Robotis, and many of the motions in this file came from Robotis.

The motion file is divided into _pages_. Pages may repeat a few times before forwarding playback to another page, or simply stopping the scripted playback.

Here's a directed graph showing the pages in the file:

![Motion file pages and their relationships](motion_4096.png)

Note that there's no constraint on pages having unique names, so their indices are shown in parenthesis.

These motions may be edited using the action editor program provided by Robotis.

We would probably benefit from moving away from this file format, as it's hard to diff and merge. An API is being added to support creation and manipulation of these files from code.

### Generating the DOT graph

In Agent.cc, include the line:

    motionScriptFile->toDotText(cout);

Run the agent, and copy the output to `motion_4096.dot`. Use this to generate a PNG image:

    dot motion_4096.dot -o motion_4096.png -Tpng

If you're going to update the version on the Git Wiki, you may like to crush it first:

    pngcrush -rem alla -brute motion_4096.png motion_4096.crushed.png