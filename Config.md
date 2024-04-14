# Configuration file

The app's settings are stored in a configuration file called config.json. The program searches for a config.json file in the following directories:
- The directory the program was launched from. This file has higher priority than any other ones.
- The user's home config directory: `~/.config/bongocat-gnu/config.json`.

If no config file is found, the application creates a config.json with the default settings in the user's home directory. [The default configuration file](https://github.com/linuxdasein/bongocat-gnu/blob/master/share/config.json) is avalable in the project source repo. 
Since version 0.3.0 config.json has a `version` field which describes the version of the app the config is suitable for. This field is used for compatibility check when a config file is loaded. The `version` field should not be altered manually, instead, when a version mismatch error is encountered, one have to generate a default config.json and then edit it.

## General settings

The configuration has a few sections determining general settings which are applied for all modes.

### Window section

In this section window parameters can be configured. The following options are supported:

- `size`: An array of two integer values corresponding to the width and height of the window in pixels.
- `offset`: An array of two integer values defining the position (in pixels) of the displayed scene relative to the upper left corner of the window.
- `scale`: A floating point value, which defines the scale applied to the objects on the scene.
- `adaptive`: A boolean value; if set to `true` window enables adaptive mode, that is the scene is scaled to fit in the window.

**Note**: Scaling enabled by the adaptive mode stacks with the explicit scaling, which is set by the `scale` option.

### Decoration section

A few global settings are placed in the `decoration` section of config.json:
- `leftHanded`: Whether you are left-handed or not. If set to true then flip the scene horizontally in OBS.
- `rgb`: An array containing three values (red, green, blue respectively) describing the desired background's RGB values.

**Note**: `scalar` is a floating-point variable, meaning you must use a decimal point. For example, if you want to set your `scalar` value to 2, you must put `2.0`.

## Mode settings

The application supports multiple modes, which are defined in the `modes` section of the configuration file. The default mode is defined by the `mode` entry. For example:
```
"mode" : "classic",
```
On startup the application searches for the corresponding configuration to the default mode in `modes` section.

## Mode specific settings

Each mode section is defined as a set of entries which define which sprites are used in scene, key bindings and cat's behaviour. A mode section
consists of the following subsections:
- `background`: defines a background image
- `mouse`: defines mouse behaviour and button actions
- `keyboard`: defines key bindings

### Mouse subsection
- `isEnabled`: `true` if mouse is enabled on the scene
- `isOnTop`: whether to draw the mouse on top of the other sprites
- `image`: path to an image to be used as the mouse sprite
- `offset`: an array of two coordinates defining sprite relative position to the mouse cursor
- `scale`: a floating point value of mouse sprite scaling
- `pawBodyColor`: An array containing three color parameters (red, green, and blue respectively) for modifying the interior color of the pointing device paw.
- `pawEdgeColor`: An array containing three color parameters (red, green, and blue respectively) for modifying the edge color of the pointing device paw.
- `pawStartingPoint`: an array of two integers, representing coordinates of the starting point (the left one in fact) of the paw holding the mouse.
- `pawEndingPoint`: an array of twon integers, representing coordinates of the ending point (the right one) of the paw holding the mouse.
- `pawBoundaryPoints`: a list of three point coordinates A, B, C, e.g.:
```
"pawBoundaryPoints": {
    "A": [146, 274],
    "B": [49, 198],
    "C": [190, 234]
}
```
where each point is a corner point of the parallelogram domain in the screen coordinates, which forms the boundary in which the mouse is allowed to move. That is by changing these points you can adjust the area where the paw holding the mouse moves.
- `buttons`: describes which sprites will be dispayed when a mouse button is pressed? e.g.:
```
"buttons": {
    "left": "path/to/image/binding/to/left/button.png",
    "rifght": "path/to/image/binding/to/right/button.png"
}
```

*Warning*: coordinates count from the top left corner of the window.

### Keyboard subsection
- `defaultImages`: an array of sprites displayed when no key is pressed down.
- `keyBindings`: an array of key bindings, where each key binding is an object of the following form:
```
{
    "images": [ "path/to/some/image.png", 
                "path/to/another/image.png" ],
    "keyCodes": [32],
    "joyCodes": [42],
    "isPersistent": false
},
```
Here the `keyCodes` is an array of ASCII key codes, `joyCodes` is an array of gamepad key codes. One can refer the code tables on the [dedicated page](Tables.md). The `images` field is an array of images to be triggered when a key from `keyCodes` or `joyCodes` array is pressed. By default, only one set of images from a particular key binding object is displayed at a time, depending on the latest pressed key. However, there is an optional flag called `isPersistent`. When it is set to `true` the key binding will continuously display images while the key is pressed down.

**Note**: key codes are not the only option to configure key bindings. Alternatively, for letter keys one can use their string representation, for example:
```
"keyCodes": ["x"]
```
Also `keyCodes` support key combinations which can be defined as a subarray, e.g.:
```
"keyCodes": [ ["k", "j"] ]
```

