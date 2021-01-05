| Command  | Example | When? |
| ------------- | ------------- | ------------- |
| `USER-RECONNECT:USER_ID`  | `USER-RECONNECT:1`  | <ul><li>Access ID deleted</li><li>Access ID changed</li><li>Channel settings edited</li><li>Channel group added</li><li>Channel group edited</li><li>Channel group deleted</li><li>IO Device edited</li><li>IO Device deleted</li><li>Location edited</li><li>Location deleted</li><li>User account deleted</li></ul> |
| `USER-ALEXA-CREDENTIALS-CHANGED:USER_ID`  | `USER-ALEXA-CREDENTIALS-CHANGED:1`  | <ul><li>Amazon Alexa hook settings updated</li><li>OAuth client removed</li></ul> |
| `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:USER_ID`  | `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:1`  | <ul><li>Google Home hook settings updated</li></ul> |
| `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:USER_ID`  | `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:1`  | <ul><li>Google Home hook settings updated</li></ul> |
| `USER-STATE-WEBHOOK-CHANGED:USER_ID`  | `USER-STATE-WEBHOOK-CHANGED-CHANGED:1`  | <ul><li>State webhook settings updated</li><li>State webhook settings deleted</li></ul> |
| `USER-MQTT-SETTINGS-CHANGED:USER_ID`  | `USER-MQTT-SETTINGS-CHANGED:1`  | <ul><li>MQTT Broker support enabled/disabled</li><li>MQTT Auth password changed</li></ul> |
| `USER-ON-DEVICE-SETTINGS-CHANGED:USER_ID,DEV_ID`  | `USER-ON-DEVICE-SETTINGS-CHANGED:1,2`  | <ul><li>Channel settings changed</li><li>IO Device settings changed</li></ul> |
| `USER-BEFORE-CHANNEL-FUNCTION-CHANGE:USER_ID,CHANNEL_ID`  | `USER-BEFORE-CHANNEL-FUNCTION-CHANGE:1,3`  | <ul><li>Before changing the channel's function</li></ul> |
| `USER-BEFORE-DEVICE-DELETE:USER_ID,DEV_ID`  | `USER-BEFORE-DEVICE-DELETE:1,2`  | <ul><li>Before deleting the IO Device</li></ul> |
| `USER-ON-DEVICE-DELETED:USER_ID`  | `USER-ON-DEVICE-DELETED:1`  | <ul><li>After deleting the IO Device</li></ul> |