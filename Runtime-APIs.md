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
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td>name</td><td>description</td></tr>
<tr><td>add(url:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>add a url to the download service, and return the download info object.</td></tr>
<tr><td>add(url:string, cachekey:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>add a url to the download service, and return the download info object.</td></tr>
<tr><td>query(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>query the download info object by info id</td></tr>
<tr><td>delete(infoid:string):boolean</td><td>cancel download task by info id, and remove everything.</td></tr>
<tr><td>pause(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>pause task by info id and return download info</td></tr>
<tr><td>resume(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>resume task by info id and return download info</td></tr>
<tr><td>stop(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]]</td><td>stop task by info id and return download info</td></tr>
<tr><td>pauseAll()</td><td>pause all tasks</td></tr>
<tr><td>resumeAll()</td><td>resume all tasks</td></tr>
<tr><td>stopAll()</td><td>stop all tasks</td></tr>
</tbody>
</table>
<!--
|| name || description ||
|| add(url:string):[[ DownloadInfo | ClassDownloadInfo ]] || add a url to the download service, and return the download info object.||
|| add(url:string, cachekey:string):[[ DownloadInfo | ClassDownloadInfo ]] || add a url to the download service, and return the download info object.||
|| query(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]] || query the download info object by info id||
|| delete(infoid:string):boolean || cancel download task by info id, and remove everything.||
|| pause(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]] || pause task by info id and return download info ||
|| resume(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]] || resume task by info id and return download info ||
|| stop(infoid:string):[[ DownloadInfo | ClassDownloadInfo ]] || stop task by info id and return download info ||
|| pauseAll() || pause all tasks ||
|| resumeAll() || resume all tasks ||
|| stopAll() || stop all tasks ||
-->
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
