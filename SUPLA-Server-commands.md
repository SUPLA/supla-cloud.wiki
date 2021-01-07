| Command  | Example | When? |
| ------------- | ------------- | ------------- |
| `USER-RECONNECT:USER_ID`  | `USER-RECONNECT:1`  | <ul><li>Access ID deleted</li><li>Access ID changed</li><li>Channel settings edited</li><li>Channel group added</li><li>Channel group edited</li><li>Channel group deleted</li><li>IO Device edited</li><li>IO Device deleted</li><li>Location edited</li><li>Location deleted</li><li>User account deleted</li></ul> |
| `CLIENT-RECONNECT:USER_ID`  | `CLIENT-RECONNECT:1`  | <ul><li>Client app's Access ID canged</li><li>Client app enabled/disabled</li><li>Client app deleted</li><li>Demo client app disabled</li></ul> |
| `IS-CLIENT-CONNECTED:USER_ID,CLIENT_APP_ID`  | `IS-CLIENT-CONNECTED:1,2`  | <ul><li>When fetching Client's app's state for the list</li></ul> |
| `IS-IODEV-CONNECTED:USER_ID,DEV_ID`  | `IS-IODEV-CONNECTED:1,2`  | <ul><li>Checking IO Device connected state</li></ul> |
| `IS-CHANNEL-CONNECTED:USER_ID,DEV_ID,CHANNEL_ID`  | `IS-CHANNEL-CONNECTED:1,2,3`  | <ul><li>Checking channel connected state</li><li>Checking channel group connected state</li></ul> |
| `GET-X-VALUE:USER_ID,DEV_ID,CHANNEL_ID`  | `GET-CHAR-VALUE:1,2,3` `GET-RGBW-VALUE:1,2,3`  | <ul><li>Checking Channel's state</li></ul> |
| `USER-ALEXA-CREDENTIALS-CHANGED:USER_ID`  | `USER-ALEXA-CREDENTIALS-CHANGED:1`  | <ul><li>Amazon Alexa hook settings updated</li><li>OAuth client removed</li></ul> |
| `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:USER_ID`  | `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:1`  | <ul><li>Google Home hook settings updated</li></ul> |
| `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:USER_ID`  | `USER-GOOGLE-HOME-CREDENTIALS-CHANGED:1`  | <ul><li>Google Home hook settings updated</li></ul> |
| `USER-STATE-WEBHOOK-CHANGED:USER_ID`  | `USER-STATE-WEBHOOK-CHANGED-CHANGED:1`  | <ul><li>State webhook settings updated</li><li>State webhook settings deleted</li></ul> |
| `USER-MQTT-SETTINGS-CHANGED:USER_ID`  | `USER-MQTT-SETTINGS-CHANGED:1`  | <ul><li>MQTT Broker support enabled/disabled</li><li>MQTT Auth password changed</li></ul> |
| `USER-ON-DEVICE-SETTINGS-CHANGED:USER_ID,DEV_ID`  | `USER-ON-DEVICE-SETTINGS-CHANGED:1,2`  | <ul><li>Channel settings changed</li><li>IO Device settings changed</li></ul> |
| `USER-BEFORE-CHANNEL-FUNCTION-CHANGE:USER_ID,CHANNEL_ID`  | `USER-BEFORE-CHANNEL-FUNCTION-CHANGE:1,3`  | <ul><li>Before changing the channel's function</li></ul> |
| `USER-BEFORE-DEVICE-DELETE:USER_ID,DEV_ID`  | `USER-BEFORE-DEVICE-DELETE:1,2`  | <ul><li>Before deleting the IO Device</li></ul> |
| `USER-ON-DEVICE-DELETED:USER_ID,DEV_ID`  | `USER-ON-DEVICE-DELETED:1,2`  | <ul><li>After deleting the IO Device</li></ul> |