Motion scripts are divided across several levels:

    Motion Script -> Stages -> Key Frames -> Sections -> Steps

## Motion Scripts

- are loaded from JSON files, one file per script
- have a name
- contain one or more stages

## Stages

- may be repeated N times in a row
- can specify p-gains and a speed value
- contain one or more key frames

## Key Frames

- specify a set of target positions for motors
- specify how many cycles it takes to reach this target
- specify an optional number of cycles to pause for after reaching the target

During the playback of the script, the time between key frames is divided into sections: PRE, MAIN, POST, PAUSE

## Sections

##### PRE

- The initial period of movement between key frames
- Speed will slowly accelerate if coming from a zero finish speed
- Speed will be constant if coming from a non-zero finish speed

##### MAIN

- A, sometimes short, period of time between PRE and POST
- May involve a very sudden change in position, depending upon the distance to travel and moveCycles

##### POST

- The final period of movement between key frames
- Speed will slowly decelerate if approaching a zero finish speed
- Speed will be constant if approaching a non-zero finish speed

## Steps

- another name for 'cycle'
- the discrete calculation unit for motor positioning
- 8ms apart (125 Hz)

---

## Valid JSON

If after editing a JSON file you see errors when loading it, run it through `jsonlint` to verify it's a valid JSON document:

    $ jsonlint -q motionscripts/flash-dance.json

If you see no output, all's well. If you still have trouble, perhaps you're not setting a required field in the document.

If `jsonlint` does detect an error, it'll tell you which line it's on:

    $ jsonlint -q CMakeLists.txt
    [Error: Parse error on line 1:
    cmake_minimum_requir
    ^
    Expecting 'STRING', 'NUMBER', 'NULL', 'TRUE', 'FALSE', '{', '[', got 'undefined']

`jsonlint` can be installed using `npm`:

    $ sudo npm install -g jsonlint

---

# Legacy

Our initial scripted motions came directly from the Robotis sample code. All motions were stored in a single fixed-size binary file, `motion_4096.bin`. This format was defined by Robotis, and many of the motions in this file came from Robotis.

The motion file is divided into _pages_. Pages may repeat a few times before forwarding playback to another page, or simply stopping the scripted playback.

Here's a directed graph showing the pages in the file:

![Motion file pages and their relationships](motion_4096.png)

Note that there's no constraint on pages having unique names, so their indices are shown separately.

These motions may be edited using the action editor program provided by Robotis.

We would probably benefit from moving away from this file format, as it's hard to diff and merge. An API is being added to support creation and manipulation of these files from code.

## Conversion

Until we have our own action editor, we may still occasionally like to use the Robotis action editor.

The APIs exist for us to convert from the action editor's file to our JSON format, however no executable is built for this purpose as yet.

For short scripts or simple changes to existing scripts, it may be easiest to just transfer the numbers directly to a JSON file.

![Bold Hearts Logo](action-editor.png)

## Generating the DOT graph

The DOT file may be generated via the function `RobotisMotionFile::toDotText(ostream& out)`.

From the DOT file, you can generate a PNG image:

    dot motion_4096.dot -o motion_4096.png -Tpng

If you're going to update the version on the Git Wiki, you may like to crush it first:

    pngcrush -rem alla -brute motion_4096.png motion_4096.crushed.png