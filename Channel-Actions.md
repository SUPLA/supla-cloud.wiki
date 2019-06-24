| Action name | Additional parameters | Example parameters
| ------------- |-------------|---|
| `OPEN` |  | |
| `CLOSE` |  | |
| `SHUT` | <li>`percentage` an integer from 0 to 100 meaning how much to shut; optional, default 100 | `{"percentage": 40}` | 
| `REVEAL` | <li>`percentage` an integer from 0 to 100 meaning how much to reveal; optional, default 100 | `{"percentage": 60}` |
| `TURN_ON` |  | |
| `TURN_OFF` |  | |
| `TOGGLE` |  | |
| `SET_RGBW_PARAMETERS` | <li>new color for the device in one of the [described formats](https://github.com/SUPLA/supla-cloud/wiki/RGB-Channels-color-formats)<li>`brightness` an integer from 0 to 100 meaning the brightness of the white controller (or dimmer); optional, default 0  | `{"color": "0x00FF00", "color_brightness": 70}`<br> `{"color": 362537, "color_brightness": 20, "brightness": 70}`<br> `{"brightness": 50}`<br> `{"color": "random", "color_brightness": 100}` |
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
| `POWERSWITCH` | `TURN_ON`, `TURN_OFF`, `TOGGLE` | 
| `LIGHTSWITCH` | `TURN_ON`, `TURN_OFF`, `TOGGLE`` | 
| `DIMMER` |  `TURN_ON`, `TURN_OFF`, `TOGGLE`, `SET_RGBW_PARAMETERS` | 
| `RGBLIGHTING` | `TURN_ON`, `TURN_OFF`, `TOGGLE`, `SET_RGBW_PARAMETERS`  | 
| `DIMMERANDRGBLIGHTING` |  `TURN_ON`, `TURN_OFF`, `TOGGLE`, `SET_RGBW_PARAMETERS`  | 
| `DEPTHSENSOR` |  -  | 
| `DISTANCESENSOR` |  -  | 
| `OPENINGSENSOR_WINDOW` |  - | 
| `MAILSENSOR` |  - | 
| `WINDSENSOR` |  -  | 
| `PRESSURESENSOR` |  -  | 
| `RAINSENSOR` |   -  | 
| `WEIGHTSENSOR` |   - | 
| `WEATHER_STATION` |  - | 
| `STAIRCASETIMER` | `TURN_ON`, `TURN_OFF`, `TOGGLE` |  