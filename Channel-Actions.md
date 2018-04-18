| Action name | Additional parameters | Example parameters
| ------------- |-------------|---|
| `OPEN` |  | |
| `CLOSE` |  | |
| `SHUT` | <li>`percentage` an integer from 0 to 100 meaning how much to shut; optional, default 100 | `{"percentage": 40}` | 
| `REVEAL` | <li>`percentage` an integer from 0 to 100 meaning how much to reveal; optional, default 100 | `{"percentage": 60}` |
| `TURN_ON` |  | |
| `TURN_OFF` |  | |
| `SET_RGBW_PARAMETERS` | <li>`color` an integer from 1 to 0xFFFFFF meaning the desired RGB color for the controller; both decimal and octal values (prefixed with `0x`) are supported; may also contain a special `random` value which will cause a random color change; optional, defualt 0<li>`color_brightness` an integer from 0 to 100 meaning the brightness of the color; required if `color` is set, ignored otherwise<li>`brightness` an integer from 0 to 100 meaning the brightness of the white controller (or dimmer); optional, default 0  | `{"color": "0x00FF00", "color_brightness": 70}`<br> `{"color": 362537, "color_brightness": 20, "brightness": 70}`<br> `{"brightness": 50}`<br> `{"color": "random", "color_brightness": 100}` |
| `OPEN_CLOSE` |  | 
| `STOP` |  |

| Channel Function        | Possible actions |
| ------------- |-------------|
| `NONE` | - | 
| `CONTROLLINGTHEGATEWAYLOCK` | - |
| `CONTROLLINGTHEGATE` | `OPEN_CLOSE` |
| `CONTROLLINGTHEGARAGEDOOR` | `OPEN_CLOSE` |
| `THERMOMETER` |  -  |
| `HUMIDITY` | - |
| `HUMIDITYANDTEMPERATURE` | - |
| `OPENINGSENSOR_GATEWAY` | - |
| `OPENINGSENSOR_GATE` | - |
| `OPENINGSENSOR_GARAGEDOOR` | - |
| `NOLIQUIDSENSOR` |-|
| `CONTROLLINGTHEDOORLOCK` | `OPEN` |
| `OPENINGSENSOR_DOOR` | - |
| `CONTROLLINGTHEROLLERSHUTTER` | `SHUT`, `REVEAL`, `STOP`  |
| `OPENINGSENSOR_ROLLERSHUTTER` |- |
| `POWERSWITCH` | `TURN_ON`, `TURN_OFF` | 
| `LIGHTSWITCH` | `TURN_ON`, `TURN_OFF` | 
| `DIMMER` |  `SET_RGBW_PARAMETERS` | 
| `RGBLIGHTING` | `SET_RGBW_PARAMETERS`  | 
| `DIMMERANDRGBLIGHTING` |  `SET_RGBW_PARAMETERS`  | 
| `DEPTHSENSOR` |  -  | 
| `DISTANCESENSOR` |  -  | 
| `OPENINGSENSOR_WINDOW` |  - | 
| `MAILSENSOR` |  - | 
| `WINDSENSOR` |  -  | 
| `PRESSURESENSOR` |  -  | 
| `RAINSENSOR` |   -  | 
| `WEIGHTSENSOR` |   - | 
| `WEATHER_STATION` |  - | 
| `STAIRCASETIMER` | `TURN_ON`, `TURN_OFF` |  