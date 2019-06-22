API accepts five ways of giving color value for an RGB channel.

1. RGB as an integer.
1. RGB in hex format.
1. RGB as an array.
1. Hue value as an integer.
1. HSV as an object.

Please refer to the table below to udnerstand what [`SET_RGBW_PARAMETERS` channel action](https://github.com/SUPLA/supla-cloud/wiki/Channel-Actions) understands and what to expect as a result.

| Request | Resulting state |
| ------------- |-------------|
| `{"color": "0xFF0000"}`|`{"color": "0xFF0000", "color_brightness": 100}`|
| `{"color": 16711680}`|`{"color": "0xFF0000", "color_brightness": 100}`|
| `{"rgb": {"red": 255, "green": 0, "blue": 0}, "color_brightness": 67}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"rgb": {"red": 255, "green": 0, "blue": 0}}`|`{"color": "0xFF0000", "color_brightness": 100}`|
| `{"rgb": {"red": 170, "green": 0, "blue": 0}}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"hue": 0}`|`{"color": "0xFF0000", "color_brightness": <<same as before>>}`|
| `{"hsv": {"hue": 0, "saturation": 100, "value": 100}}`|`{"color": "0xFF0000", "color_brightness": 100}`|
| `{"color": "0xFF0000", "color_brightness": 67}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"color": "0xAA0000"}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"hue": 0, "color_brightness": 67}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"hsv": {"hue": 0, "saturation": 100, "value": 67}}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"hsv": {"hue": 0, "saturation": 100, "value": 100}, "color_brightness": 67}`|`{"color": "0xAA0000", "color_brightness": 67}`|
| `{"hsv": {"hue": 139, "saturation": 90, "value": 82}}`|`{"color": "0x15D151", "color_brightness": 82}`|
| `{"color": "random"}`|`{"color": "0x87CEFA", "color_brightness": <<same as before>>}` (example)|