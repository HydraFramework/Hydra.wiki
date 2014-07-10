# RegistryServices
* Lua APIs
```
local my = registry.getService("myservice")
my:foo()
```
* iOS APIs
```ObjectiveC
[[ESRegistry getInstance] registerService: @"MyService" withName: @"myservice"];
```
* Android APIs
```
ESRegistry.getInstance().registerService("myservice", MyServiceImpl.class);
```