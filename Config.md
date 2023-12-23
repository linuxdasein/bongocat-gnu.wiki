# Configuration

The app's settings are stored in a configuration file called config.json. The program searches for a config.json file in the following directories:
- The directory the program was launched from. This file has higher priority than the other ones.
- The user's home config directory: `~/.config/bongocat-gnu/config.json`.

If no config file is found, the application creates a config.json with the default settings in the user's home directory.

## General settings

The applications has a few predefined modes, which are switched by the `mode` entry in the configuration file. For example:
```
"mode" : "osu",
```
The available modes are: `osu` for osu!, `taiko` for osu!taiko, `ctb` for osu!catch, `mania` for osu!mania, `custom` for the custom mode, `classic` for the classic mode.

### Window section

In this section windows parameters can be configured. The following options are supported:

- `size`: An array of two integer values corresponding to the width and height of the window in pixels.
- `offset`: An array of two integer values defining the position (in pixels) of the displayed scene relative to the upper left corner of the window.
- `scale`: A floating point value, which defines the scale applied to the objects on the scene.
- `adaptive`: A boolean value; if set to `true` window enables adaptive mode, that is the scene is scaled to fit in the window.

**Note**: Scaling enabled by the adaptive mode stacks with the explicit scaling, which is set by the `scale` option.

### Decoration section

A few global settings are placed in the `decoration` section of config.json:
- `leftHanded`: Whether you are left-handed or not. If set to true then flip the scene horizontally in OBS.
- `rgb`: An array containing three values (red, green, blue respectively) describing the desired background's RGB values.
- `offsetX`, `offsetY`, `scalar`: Parameters to calibrate the device's position and scaling. The first number in each list is for calibrating the mouse (i.e. mouse.png), while the second is for calibrating the tablet (i.e. tablet.png).

**Note**: `scalar` is a floating-point variable, meaning you must use a decimal point. For example, if you want to set your `scalar` value to 2, you must put `2.0`.

### Mouse paw section

Global mouse paw settings are stored in this section. Options in this section are applied to all modes expect the classic mode, which has its own specific settings in the corresponding section.
- `pawStartingPoint`: an array of two integers, representing coordinates of the starting point (the left one in fact) of the paw holding the mouse.
- `pawEndingPoint`: an array of twon integers, representing coordinates of the ending point (the right one) of the paw holding the mouse.
- `pawBoundaryPoints`: a list of three point coordinates A, B, C, e.g:
```
"pawBoundaryPoints": {
    "A": [146, 274],
    "B": [49, 198],
    "C": [190, 234]
}
```
where each point is a corner point of the parallelogram domain in the screen coordinates, which forms the boundary the mouse is allowed to move in. That is by changing these points you can adjust the area where the paw holding the mouse moves.

## Modes configuration

The settings for each mode are stored in the corresponding section.

### osu! mode

- `mouse`: Whether you are using a mouse.
- `paw`: An array containing three color parameters (red, green, and blue respectively) for modifying the interior color of the pointing device paw.
- `pawEdge`: An array containing three color parameters (red, green, and blue respectively) for modifying the edge color of the pointing device paw.
- `key1`, `key2`: arrays containing virtual key-codes of your Key 1 and Key 2 accordingly. For example, if key 1 contains 90 and 65 corresponding to Z and A key (i.e. "key1": [90, 65]), then each of these keys will trigger the left-key-press animation.
- `smoke`: arrays containing virtual key-codes of your smoke key.
- `wave`: arrays containing virtual key-codes of the waving bindings.
- `toggleSmoke`: Whether you want smoke key to be push or toggle.

**Note**: key codes are not the only option to configure key bindings. Alternatively, for letter keys one can use their string representation, for example:
```
"key1": ["x"]
```

*Warning*: `key1` and `key2` and wave must not contain similar values. If you are having trouble with duplicate keybinds, try adding `"wave": []`.

### osu!taiko mode

- `leftCentre`: an array containing virtual key-codes of your left centre key.
- `rightCentre`: an array containing virtual key-codes of your right centre key.
- `leftRim`: an array containing virtual key-codes of your left rim key.
- `rightRim`: an array containing virtual key-codes of your right rim key.

*Warning*: `leftCentre` and `leftRim` must not contain similar values; `rightCentre` and `rightRim` must not contain similar values.

### osu!catch mode

- `left`: an array containing virtual key-codes of your left key.
- `right`: an array containing virtual key-codes of your right key.
- `dash`: an array containing virtual key-codes of your dash key.

*Warning*: left and right must not contain similar values.

### osu!mania mode

Currently, only osu!mania 4K and 7K are supported.

- `4K`: Whether you are playing 4K mode (then set this to false), or 7K mode (set this to true).
- `key4K`: an array containing 4 virtual key-codes of your 4K mania bindings.
- `key7K`: an array containing 7 virtual key-codes of your 7K mania bindings.

### custom mode

The custom mode is intended to be as much configurable as possible. The documentation for this mode is placed on the [separate page](Custom.md). 

*TODO*: One day there should be only one "custom" mode left, and all other modes should become config presets for the custom mode.  

### classic mode

- `pawStartingPoint`: coordinates of the left point of the paw holding the mouse
- `pawEndingPoint`: coordinates of the right point of the paw holding the mouse
- `pawBoundaryPoints`: coordinates of the three boundary points. These have the same meaning as ones in the mouse paw section, but only specific for classic mode.
- `paw`, `pawEdge`: the same settings as the ones in osu mode, but only specific for classic mode.

*Warning*: coordinates count from the top left corner of the window
