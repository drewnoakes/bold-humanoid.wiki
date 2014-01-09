_(This document talks about the configuration of the agent. See also [Robot Linux Configuration](RobotConfiguration).)_

---

Agent configuration data is specified between two types of files.

# Files

### `configuration-<team|location|agent>.json`

This file contains values for the various settings within the agent. For example:

    {
        "inherits": "configuration-team.json",

        "vision":
        {
            "enabled": true,
            "focal-length": 0.025
        }
    }

This specifies the setting with path `vision.enabled` has the boolean value `true`, and `vision.focal-length` has double value `0.025`.

Note that this file inherits from `configuration-team.json`. Inherited configuration will be used for any properies not defined explicitly within this document. Parents may in turn have parents, allowing for a cascase of configuration data.

We use three levels of configuration file, cascading in the following top-down order:

1. Agent level - specific to this agent, such as uniform number or calibration data
2. Location level - specific to a given location, such as colour labels and camera settings
3. Team level - general configuration with default values for all robots

There is only one team level file. There may be several location files (eg. Hatfield, Magdeburg, Eindhoven2013), and there will always be one agent level file per robot. The agent-level file is not version controlled.

### `configuration-metadata.json`

This file specifies what settings are available at runtime in the system and contains more detail about each setting.

    {
        "vision":
        {
            "enabled":
            {
                "type": "bool",
                "default": false,
                "readonly": false,
                "advanced": true
            },
            "focal-length":
            {
                "type": "double",
                "default": 0.025,
                "min": 0.01,
                "max": 1,
                "readonly": true
            }
        }
    }

Here we see some of the properties specified for settings. Different setting types may have their own properties.

# Usage in code

## Settings

Settings adhere to the following (incomplete, illustrative) contract:

    template<typename T>
    class Setting<T>
    {
    public:
       T getValue() const;

       bool setValue(T value);
    }

Settings are created during the startup initialisation phase from the `configuration-metadata.json` file and other initialisation processes such as the camera capability interrogation.

Instances of `Setting<T>*` are obtained from the static `Config` class, as follows:

    Setting<bool>* isVisionEnabledSetting = Config::getSetting<bool>("vision.enabled");

The value of the setting may be checked, and modified:

    // read the current value
    bool isEnabled = isVisionEnabledSetting->getValue();

    // toggle the value
    isVisionEnabledSetting->setValue(!isEnabled);

Some settings are readonly, such as the `vision.focal-length` example given above. These are set at startup from the `configuration.json` file (if present, otherwise the default from `configuration-metadata.json` is used) and will not change throughout the lifetime of the process. Attempts to modify a readonly setting will throw an exception.

As these values do not change, you may read them out once and avoid the cost of indirect access via the `Setting<T>`. For example:

    class VisionThing
    {
    public:
        VisionThing()
        : d_focalLength(Config::getStaticValue<double>("vision.focal-length"))
        {}

    private:
        const double d_focalLength;
    }

# Round Table

The Round Table application allows runtime introspection of all setting values via the _Config_ module. Individual modules expose settings for modification as well.

Attempts to set incorrect values are blocked and original values reverted.

Changes made in one running web app are broadcast to other observers, whose UI state updates.
