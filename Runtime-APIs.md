Constants
======================================================
Global Events:
------------------------------------------------------
```lua
--Device Events
DEVICE_SHAKE = "Shake"
PUSH_TOKEN_UPDATED = "PushTokenUpdated"
PUSH_NOTIFICATION = "PushNotification"
HANDLE_OPEN_URL = "HandleOpenURL"

NETWORK_TYPE_CHANGED = "NetworkTypeChanged"

--FW Events
FW_HTTP_403_3_1 = "FW_HTTP_403_3_1"
FW_HTTP_403_2_2 = "FW_HTTP_403_2_2"
```
***
Sample Code (Listen for Device Shake Event):
```lua
local Event = require "framework.event"
Event.gbind(Event.DEVICE_SHAKE, function(e)
    print(e)
end)
```
