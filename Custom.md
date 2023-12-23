# Custom mode

In order to enable the custom mode, you need to set `mode` to `custom`. The mode's settings are represented by the `"custom"` section in the config file.

## Creating custom configurations

A minimal configuration must specify two fields:

- `background`: defines a background image for the custom mode.
- `keyContainers`: an array of key containers. These key containers are independent, so if multiple containers are activated, all of them are going to be displayed.

Each key container has two fields:

- `defaultImage`, which is used when no keys in the container are being pressed (hence default).
- `keys`: an array defining keys, which will be used to trigger images. These keys cannot mutually coexist (i.e. only one key will be triggered even if you activate multiple keys at once).

### Key configuration

key triggers are configured by the structure consisting of two fields:

- `keyCodes`: an array of ASCII key-codes that will trigger the image when pressed.
- `image`: the path of the image that will be displayed when one of the previously mentioned key-codes is pressed.

For example:
```
{
    "image": "img/taiko/rightcentre.png",
    "keyCodes": [67]
}
```
will trigger the `img/taiko/rightcentre.png` image when you press C (aka key-code 67).

For example:

```
{
    "defaultImage": "img/taiko/rightup.png",
    "keys": [
        {
            "image": "img/taiko/rightcentre.png",
            "keyCodes": [67]
        },
        {
            "image": "img/taiko/rightrim.png",
            "keyCodes": [86]
        }
    ]
}
```
represents the key container for the right hand. Here, if neither the right centre nor the right rim is pressed, `img/taiko/rightup.png` will be shown. On the other hand, if either or both are pressed, then only one of `img/taiko/rightcentre.png` or `img/taiko/rightrim.png` is shown.


## Mouse configuration

There are several options to configure the mouse:

- `mouse`: false,
- `mouseImage`: an image that will be used as the mouse sprite
- `mouseOnTop`: whether to draw the mouse on top of the other sprites
- `offsetX`: horizontal mouse offset
- `offsetY`: vertical mouse offset
- `scalar`: scaling of the mouse sprite
