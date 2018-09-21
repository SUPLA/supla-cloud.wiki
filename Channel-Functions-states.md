| Function        | State (example) | Description |
| ------------- |-------------|-----|
| `NONE` | `{}` | - | 
| `CONTROLLINGTHEGATEWAYLOCK` | `{"hi": true, "partial_hi": false}` | `hi` is either `true` or `false` depending on paired opening sensor state; the `hi` value is provided only if the channel has [`param2`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has opening sensor chosen) |
| `CONTROLLINGTHEGATE` | `{"hi": true}` | `hi` is either `true` or `false` depending on paired opening sensor state; the `hi` value is provided only if the channel has [`param2`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has opening sensor chosen); `partial_hi` is either `true` or `false` depending on paired secondary opening sensor state; the `partial_hi` value is provided only if the channel has [`param3`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has secondary opening sensor chosen) |
| `CONTROLLINGTHEGARAGEDOOR` | `{"hi": true}` | `hi` is either `true` or `false` depending on paired opening sensor state; the `hi` value is provided only if the channel has [`param2`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has opening sensor chosen) |
| `THERMOMETER` | `{"temperature": 20.38}` | `temperature` contains current value of temperature provided by the sensor (including [possibly configured delta adjustment](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters)), in Celsius |
| `HUMIDITY` | `{"humidity": 50.4}` | `humidity` contains current value of humidity provided by the sensor (including [possibly configured delta adjustment](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters)), in percent; possible values from 0 to 100 |
| `HUMIDITYANDTEMPERATURE` | `{"temperature": 20.38, "humidity": 50.4}` | see above |
| `OPENINGSENSOR_GATEWAY` | `{"hi": true}` | `hi` is either `true` or `false` depending on sensor state |
| `OPENINGSENSOR_GATE` | `{"hi": true}` | see above |
| `OPENINGSENSOR_GARAGEDOOR` | `{"hi": true}` | see above |
| `NOLIQUIDSENSOR` | `{"hi": true}` | see above |
| `CONTROLLINGTHEDOORLOCK` | `{"hi": true}` | see above |
| `OPENINGSENSOR_DOOR` | `{"hi": true}` | see above |
| `CONTROLLINGTHEROLLERSHUTTER` | `{"hi": true, "is_calibrating": false, "shut": 42}` | `hi` is either `true` or `false` depending on paired opening sensor state; the `hi` value is provided only if the channel has [`param2`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has opening sensor chosen); the `is_calibrating` is `true` if the roller shutter has calibration in progres or if it hasn't been finished for whatever reason; `shut` is provided regardles off `is_calibrating` state and is an integer from 0 to 100, meaning the percantage of rolette being closed |
| `OPENINGSENSOR_ROLLERSHUTTER` | `{"hi": true}` | `hi` is either `true` or `false` depending on sensor state |
| `POWERSWITCH` | `{"on": true}` | `on` is either `true` or `false` depending on the switch state |
| `LIGHTSWITCH` | `{"on": true}` | see above |
| `DIMMER` | `{"brightness": 42}` | `brightness` contains current dimmer brightness value in percent, integer from 0 to 100 | 
| `RGBLIGHTING` | `{"color": "0x7A266B", "color_brightness": 42}` | `color` contains the integer (hex) value of a current color, ranging from `0x000001` to `0xFFFFFF`; `color_brightness` is a color brightness in percent, integer from 0 to 100 | 
| `DIMMERANDRGBLIGHTING` | `{"brightness": 42, "color": "0x7A266B", "color_brightness": 42}` | see above | 
| `DEPTHSENSOR` | `{"depth": 34.3}` | `depth` contains current sensor value | 
| `DISTANCESENSOR` | `{"distance": 34.3}` | `distance` contains current sensor value  | 
| `OPENINGSENSOR_WINDOW` | `{"hi": true}` | `hi` is either `true` or `false` depending on sensor state | 
| `MAILSENSOR` | `{"hi": true}` | see above |
| `WINDSENSOR` | `{}` | | 
| `PRESSURESENSOR` | `{}` | | 
| `RAINSENSOR` | `{}` | |
| `WEIGHTSENSOR` | `{}` | |
| `WEATHER_STATION` | `{}` | | 
| `STAIRCASETIMER` | `{"on": true}` | `on` is either `true` or `false` depending on the switch state | 