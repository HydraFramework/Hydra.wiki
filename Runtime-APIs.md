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

Services
======================================================
download
------------------------------------------------------
* add(url:string):[[ DownloadInfo | ClassDownloadInfo ]]
* add(url:string, cachekey:string):[[ DownloadInfo | ClassDownloadInfo ]]
* query(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]
* delete(infoid:string):boolean
* pause(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]
* resume(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]
* stop(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]
* pauseAll
* resumeAll
* stopAll

appmanagement
------------------------------------------------------
documentpreview
------------------------------------------------------
location
------------------------------------------------------
locale
------------------------------------------------------
email
------------------------------------------------------
screen
------------------------------------------------------
