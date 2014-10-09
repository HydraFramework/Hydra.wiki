1. module 只是普通静态工具类，如果要访问外部实例，只有通过方法传进来，或者只是为了共享代码，那么不用module，使用以下代码以在当前环境注册方法。
```lua
load("some script", "", "t", _ENV)()
-- or
local base = require "framework.base"
base.loadScript("lua/xxx.lua", _ENV, ...)
```