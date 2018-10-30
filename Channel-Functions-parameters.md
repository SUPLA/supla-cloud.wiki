| Function        | `param1` | `param2`  | `param3` | `textParam1` | `textParam2` | `textParam3` | 
| ------------- |-------------| -----|-----|-----|-----|-----|
| `NONE` |  |  |  |   |  |  |
| `CONTROLLINGTHEGATEWAYLOCK` | opening time in ms, 500 - 10000 | id of the opening sensor |  |  |  |  |
| `CONTROLLINGTHEGATE` | opening time in ms, 500 - 2000 | id of the opening sensor | id of the secondary opening sensor |  |  |  |
| `CONTROLLINGTHEGARAGEDOOR` | opening time in ms, 500 - 2000 | id of the opening sensor  |  |  |  |  |
| `THERMOMETER` |  | temperature adjustment in 0.01&deg;C, -1000 - 1000 |  |  |  |  |
| `HUMIDITY` |  |  | humidity adjustment in 0.01%, -1000 - 1000 |  |  |  |
| `HUMIDITYANDTEMPERATURE` |  | temperature adjustment in 0.01&deg;C, -1000 - 1000 | humidity adjustment in 0.01%, -1000 - 1000 |  |  |  |
| `OPENINGSENSOR_GATEWAY` | id of the controlling channel |  | inverted logic (0 or 1) |  |  |  |
| `OPENINGSENSOR_GATE` | id of the controlling channel | id of the secondary controlling channel | inverted logic (0 or 1) |  |  |  |
| `OPENINGSENSOR_GARAGEDOOR` | id of the controlling channel |  | inverted logic (0 or 1) |  |  |  |
| `NOLIQUIDSENSOR` |  |  | inverted logic (0 or 1) |  |  |  |
| `CONTROLLINGTHEDOORLOCK` | opening time in ms, 500 - 10000 | id of the opening sensor |  |  |  |  |
| `OPENINGSENSOR_DOOR` | id of the controlling channel |  | inverted logic (0 or 1) |  |  |  |
| `CONTROLLINGTHEROLLERSHUTTER` | opening time in 0.1s, 0 - 3000 | id of the opening sensor |  |  |  |  |
| `OPENINGSENSOR_ROLLERSHUTTER` | id of the controlling channel |  | inverted logic (0 or 1) |  |  |  |
| `POWERSWITCH` |  |  |  |   |  |  |
| `LIGHTSWITCH` |  |  |  |   |  |  |
| `DIMMER` |  |  |  |   |  |  |
| `RGBLIGHTING` |  |  |  |   |  |  |
| `DIMMERANDRGBLIGHTING` |  |  |  |   |  |  |
| `DEPTHSENSOR` |  |  |  |   |  |  |
| `DISTANCESENSOR` |  |  |  |   |  |  |
| `OPENINGSENSOR_WINDOW` |  |  | inverted logic (0 or 1) |  |  |  | 
| `MAILSENSOR` |  |  | inverted logic (0 or 1) |   |  |  |
| `WINDSENSOR` |  |  |  |   |  |  |
| `PRESSURESENSOR` |  |  |  |   |  |  |
| `RAINSENSOR` |  |  |  |   |  |  |
| `WEIGHTSENSOR` |  |  |  |   |  |  |
| `WEATHER_STATION` |  |  |  |   |  |  |
| `STAIRCASETIMER` | on time in 0.1s, 0 - 36000  |  |  |   |  |  |
| `ELECTRICITYMETER`  |  | price per unit 0 - 1000 / 100 (0.01 precision) | impulses/unit 0-1000000 | currency (empty or /^[A-Z]{3}$/) | custom unit (empty or string length <= 4 ) - *only when channel type is set to IMPULSECOUNTER |  |
| `GASMETER`  |  | price per unit 0 - 1000 / 100 (0.01 precision) | impulses/unit 0-1000000 | currency (empty or /^[A-Z]{3}$/) | custom unit (empty or string length <= 4 ) |  |
| `WATERMETER`  |  | price per unit 0 - 1000 / 100 (0.01 precision) | impulses/unit 0-1000000 | currency (empty or /^[A-Z]{3}$/) | custom unit (empty or string length <= 4 ) |  |