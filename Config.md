Configuration data is specified between two files.

# Files

### `configuration.json`

This file contains values for the various settings within the agent. For example:

    {
        "vision":
        {
            "enabled": true,
            "focal-length": 0.025
        }
    }

This specifies the setting with path `vision.enabled` has the boolean value `true`, and `vision.focal-length` has double value `0.025`.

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
