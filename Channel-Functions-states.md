| Function        | State (example) | Description |
| ------------- |-------------|-----|
| `NONE` | `{}` | - | 
| `CONTROLLINGTHEGATEWAYLOCK` | `{"hi": true}` | `hi` is either `true` or `false` depending on paired opening sensor state; the `hi` value is provided only if the channel has [`param2`](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters) set (i.e. has opening sensor chosen) |
| `CONTROLLINGTHEGATE` | `{"hi": true}` | see above |
| `CONTROLLINGTHEGARAGEDOOR` | `{"hi": true}` | see above |
| `THERMOMETER` | `{"temperature": 20.38}` | `temperature` contains current value of temperature provided by the sensor (including [possibly configured delta adjustment](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters)), in Celsius |
| `HUMIDITY` | `{"humidity": 50.4}` | `humidity` contains current value of humidity provided by the sensor (including [possibly configured delta adjustment](https://github.com/SUPLA/supla-cloud/wiki/Channel-Functions-parameters)), in percent; possible values from 0 to 100 |
| `HUMIDITYANDTEMPERATURE` | `{"temperature": 20.38, "humidity": 50.4}` | see above |
| `OPENINGSENSOR_GATEWAY` | `{"hi": true}` | `hi` is either `true` or `false` depending on sensor state |
| `OPENINGSENSOR_GATE` | `{"hi": true}` | see above |
| `OPENINGSENSOR_GARAGEDOOR` | `{"hi": true}` | see above |
| `NOLIQUIDSENSOR` | `{"hi": true}` | see above |
| `CONTROLLINGTHEDOORLOCK` | `{"hi": true}` | see above |
| `OPENINGSENSOR_DOOR` | `{"hi": true}` | see above |

| `CONTROLLINGTHEROLLERSHUTTER` | opening time in 0.1s, 0 - 3000 | id of the opening sensor |  |
| `OPENINGSENSOR_ROLLERSHUTTER` | id of the controlling channel |  | inverted logic (0 or 1) |
| `POWERSWITCH` |  |  |  | 
| `LIGHTSWITCH` |  |  |  | 
| `DIMMER` |  |  |  | 
| `RGBLIGHTING` |  |  |  | 
| `DIMMERANDRGBLIGHTING` |  |  |  | 
| `DEPTHSENSOR` |  |  |  | 
| `DISTANCESENSOR` |  |  |  | 
| `OPENINGSENSOR_WINDOW` |  |  | inverted logic (0 or 1) | 
| `MAILSENSOR` |  |  | inverted logic (0 or 1) | 
| `WINDSENSOR` |  |  |  | 
| `PRESSURESENSOR` |  |  |  | 
| `RAINSENSOR` |  |  |  | 
| `WEIGHTSENSOR` |  |  |  | 
| `WEATHER_STATION` |  |  |  | 
| `STAIRCASETIMER` | on time in 0.1s, 0 - 36000  |  |  | 