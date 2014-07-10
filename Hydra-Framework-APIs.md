# RegistryServices
* Lua APIs
```
local my = registry.getService("myservice")
my:foo()
```
* iOS APIs
```Objective-C
// MyService has @protocol(IService)
[[ESRegistry getInstance] registerService: @"MyService" withName: @"myservice"];
```
* Android APIs
```Java
// MyServiceImpl instanceof IService
ESRegistry.getInstance().registerService("myservice", MyServiceImpl.class);
```