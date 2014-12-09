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

OnBackground = "OnBackground"
OnForeground = "OnForeground"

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
-- Lua 5.2
Event.gbind(Event.DEVICE_SHAKE, function(e)
    print(e)
end, _ENV)
```
Sample Code (Monitor background/foreground):
```lua
local Event = require "framework.event"
Event.gbind("OnBackground", function()
    print("OnBackgroundOnBackground")
end)
Event.gbind("OnForeground", function()
    print("OnForegroundOnForeground")
end)
-- Lua 5.2
Event.gbind("OnBackground", function()
    print("OnBackgroundOnBackground")
end, _ENV)
Event.gbind("OnForeground", function()
    print("OnForegroundOnForeground")
end, _ENV)

```

Services
======================================================
device
------------------------------------------------------
```lua
local deviceservice = registry.getService("device")
for k,v in pairs(deviceservice) do
	print(k,v)
end

while true do
	print(deviceservice.batteryLevel) -- [16:18:27.236] 0.89999997615814
	print(deviceservice.wlan)  -- [16:18:27.242] true
	print(deviceservice.userAgent) -- [16:18:27.243] Mozilla/5.0 (iPhone; CPU iPhone OS 7_1 like Mac OS X) AppleWebKit/537.51.2 (KHTML, like Gecko) Mobile/11D167 MaryKayMobility/1.2.0
	deviceservice.flashlight = not deviceservice.flashlight
	deviceservice.statusBarHidden = not deviceservice.statusBarHidden
	deviceservice:vibrate()
	sleep(5)
	deviceservice:playSoundFile("tap.aif")
	sleep(5)
end

--[[
[16:18:27.223] os.version	7.1
[16:18:27.224] modelId	iPhone4,1
[16:18:27.224] framework.version	1.2.0
[16:18:27.224] locale	zh_CN
[16:18:27.224] macaddress	02:00:00:00:00:00
[16:18:27.224] manufacturer	Apple
[16:18:27.224] language	zh-Hans
[16:18:27.225] identifier	A27997B2-9B8D-46C8-BEDD-825017A58A72
[16:18:27.225] __id__	userdata: 0x165f9854
[16:18:27.225] os.name	IOS
[16:18:27.225] retina	true
[16:18:27.225] uuid	A27997B2-9B8D-46C8-BEDD-825017A58A72
[16:18:27.225] type	Mobile
[16:18:27.225] model	iPhone 4S
[16:18:27.225] resolutionHeight	460
[16:18:27.226] resolutionWidth	320
[16:18:27.226] networkType	WCDMA
[16:18:27.226] framework.name	com.marykay.china.mobilityApp

[16:18:27.236] 0.89999997615814
[16:18:27.242] true
[16:18:27.243] Mozilla/5.0 (iPhone; CPU iPhone OS 7_1 like Mac OS X) AppleWebKit/537.51.2 (KHTML, like Gecko) Mobile/11D167 MaryKayMobility/1.2.0
]]
```
localnotification
------------------------------------------------------
```lua
	local localnotificationservice = registry.getService("localnotification")
	localnotificationservice:clear() -- remove all if required.
	localnotificationservice:add{
		sound = localnotificationservice.defaultSound,
		title = "You have a new message.",
		action = "ClickMe",
		datetime = os.time() + 10, -- 10s later
		body = {id = "0001"} -- any table map.
	}

	local Event = require "framework.event"
	local json = require "json"
	Event.gbind(Event.PUSH_NOTIFICATION, function(e)
		print(json.encode(e.body))
	end)
```
download
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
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
python /Library/Python/2.7/site-packages/markdown2.py -x wiki-tables FOO.txt
|| *name* || *description* ||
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
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>installFile(filePath:string, appId:string):boolean</td><td>install app from local path (path from downloadinfo)</td></tr>
<tr><td>installURL(url:string, appId:string):boolean</td><td>install app from remote url</td></tr>
<tr><td>scan()</td><td>refresh installed apps</td></tr>
<tr><td>remove(appId:string, withData:boolean = false):boolean</td><td>remove app, if not removeAll, app data will not be removed.</td></tr>
<tr><td>list(category:string):[[EOSList|ClassEOSList]]</td><td>list apps by category</td></tr>
<tr><td>pathForApp(appId:string):string</td><td>return app's absolute path by appId</td></tr>
<tr><td>getAppSandbox(appId:string):[[AppSandbox|ClassAppSandbox]]</td><td>return the sandbox by appId</td></tr>
<tr><td>getPageSandbox(appId:string, pageId:string = nil):[[PageSandbox|ClassPageSandbox]]</td><td>get page sandbox by appId and pageId, if pageId was not set, return the page sandbox of the default page.</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| installFile(filePath:string, appId:string):boolean || install app from local path (path from downloadinfo) ||
|| installURL(url:string, appId:string):boolean || install app from remote url ||
|| scan() || refresh installed apps ||
|| remove(appId:string, withData:boolean = false):boolean || remove app, if not removeAll, app data will not be removed. ||
|| list(category:string):[[EOSList|ClassEOSList]] || list apps by category ||
|| pathForApp(appId:string):string || return app's absolute path by appId ||
|| getAppSandbox(appId:string):[[AppSandbox|ClassAppSandbox]] || return the sandbox by appId ||
|| getPageSandbox(appId:string, pageId:string = nil):[[PageSandbox|ClassPageSandbox]] || get page sandbox by appId and pageId, if pageId was not set, return the page sandbox of the default page.||
-->
documentpreview
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>preview(path:string):void</td><td>preview document.</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| preview(path:string):void || preview document. ||
-->
location
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>addLocationWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]]</td><td>add location watcher, will be called when location changes. callback(location:[[LuaLocation|ClassLuaLocation]])</td></tr>
<tr><td>addHeadingWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]]</td><td>add heading watcher, will be called when heading changes. callback(heading:[[LuaHeading|ClassLuaHeading]])</td></tr>
<tr><td>start():boolean</td><td>start location service</td></tr>
<tr><td>stop():boolean</td><td>stop location service</td></tr>
<tr><td>newLocation(latitude:float,longitude:float):[[LuaLocation|ClassLuaLocation]]</td><td>create a new [[LuaLocation|ClassLuaLocation]] Object</td></tr>
</tbody>
</table>
</table>
<!--
|| *name* || *description* ||
|| addLocationWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]] || add location watcher, will be called when location changes. callback(location:[[LuaLocation|ClassLuaLocation]]) ||
|| addHeadingWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]] || add heading watcher, will be called when heading changes. callback(heading:[[LuaHeading|ClassLuaHeading]]) ||
|| start():boolean || start location service ||
|| stop():boolean || stop location service ||
|| newLocation(latitude:float,longitude:float):[[LuaLocation|ClassLuaLocation]] || create a new [[LuaLocation|ClassLuaLocation]] Object ||
-->
locale
------------------------------------------------------
use locale directly, e.g. 
```lua
local locale = registry.getService("locale")
print(locale["some.locale.key"])
```
email
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
</tbody>
</table>
<!--
|| *name* || *description* ||
-->
```lua
	local emailservice = registry.getService("email")
	emailservice:send{
		subject = "Subject",
		recipients = {"test@hp.com"},
		ccrecipients = {"test@hp.com"},
		bccrecipients = {"test@hp.com"},
		body = "Message Body",
		attachments = {
			{
				name = "snapshot.png",
				mime = "image/png",
				data = _root.snapshot:getPNGData()
			}
		}
	}
```
screen
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
</tbody>
</table>
<!--
|| *name* || *description* ||
-->
contacts
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>load(func:[[LuaFunction|ClassLuaFunction]]):void</td><td>load contacts, func will be invoked on complete</td></tr>
<tr><td>addChangeWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]]</td><td>func will be invoked on contacts changes.</td></tr>
<tr><td>getAll():List</td><td>get all contacts List, item in list: [[LuaRecord|ClassLuaRecord]]</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| load(func:[[LuaFunction|ClassLuaFunction]]):void || load contacts, func will be invoked on complete ||
|| addChangeWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]] || func will be invoked on contacts changes. ||
|| getAll():List || get all contacts List, item in list: [[LuaRecord|ClassLuaRecord]] ||
-->
```lua
	local contactsService = registry.getService("contacts")
	local watcher = contactsService:addChangeWatcher(function(...)
		print(...)
	end)
	contactsService:load(function(cs, success)
		print(cs, success)
		for i,v in ipairs(cs.all) do
			for i2,v2 in pairs(v) do
				print(i2,v2)
			end
			print(i,v.fullName, json.encode(v.phones))
		end
	end)
```
image
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>load(filePath):[[LuaImage|ClassLuaImage]]</td><td>load image from file.</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| load(filePath):[[LuaImage|ClassLuaImage]] || load image from file. ||
-->
```lua
	local imageservice = registry.getService("image")
	local img = imageservice:load(filePath)
	local width,height = img:getSize()
	local scalew = width / 100
	local scaleh = height / 100
	local scale = math.min(scalew, scaleh)
	local scaled = img:scale(width/scale, height/scale)
```
photo
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>load(func:[[LuaFunction|ClassLuaFunction]]):void</td><td>load photos, func will be invoked on complete</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| load(func:[[LuaFunction|ClassLuaFunction]]):void || load photos, func will be invoked on complete ||
-->
```lua
	local photoservice = registry.getService("photo")
	photoservice:load(function(groups)
		for k,group in pairs(groups) do
			print(group.name, group.type)
			for i,v in ipairs(group.photos) do
				print(i,v) -- v is kind of LuaImage
			end
		end
	end)
```
Open APIs
======================================================
[sqlite3](http://lua.sqlite.org/index.cgi/doc/tip/doc/lsqlite3.wiki) <br/>
[sqlcipher](http://sqlcipher.net/sqlcipher-api/) <br/>
[lua sqlite3](http://lua.sqlite.org/index.cgi/doc/tip/doc/lsqlite3.wiki) <br/>

Push
======================================================
```lua
local utils = require "framework.utils"
local base = require "framework.base"
local Event = require "framework.event"

Event.gbind(Event.PUSH_TOKEN_UPDATED, function(e)
    print(e.token) -- nil on fail
end)

Event.gbind(Event.PUSH_NOTIFICATION, function(e)
    print(e.alert, e.badge, e.body)

    print(base.getGSandbox():get("notification_data")) -- any place you want after app launch.
    base.getGSandbox():put("notification_data", nil) -- clear data
end)

utils.requestPushToken()
```

ORMLite
======================================================
[[ORMLite|ClassORMLite]]

Pass Values Between Pages
======================================================
[[Pass Values Between Pages|PassValuesBetweenPages]]
