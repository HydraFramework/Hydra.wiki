```lua
local orm = require "framework.orm"
```
### New Context
local context = orm.new(&lt;db&gt;, {
  ["tablename"] = &lt;table definition map&gt;,
  ...
})
```lua
local db = sqlite3.open(sandbox:resolveFile("data:///testorm2.sqlite"))
local blob_model = {
    -- ["id"] = "integer primary key", -- id is not required to define.
    ["path"] = "text",
    ["temppath"] = "text",
    ["name"] = "text",
    ["typeid"] = "integer",
    ["contenttype"] = "text",
    ["md5"] = "text",
    ["size"] = "integer",
    ["status"] = "integer default 0"
}

local block_model = {
    ["blobid"] = "integer",
    ["bg"] = "integer default 0",
    ["ed"] = "integer default 0",
    ["hash"] = "text",
    ["status"] = "integer"
}

local context = orm.new(db, {
    ["blob"] = blob_model,
    ["block"] = block_model
})
```
### insert row
local row = context.&lt;tablename&gt;("new|insert", {modelmap})
```lua
local row = context.blob("new", {
    path = "test",
    size = 123
})
```
### update row
```lua
row.path = nil
row.typeid = "2"
row:update()
```
### get all or by condition
local results = context.&lt;tablename&gt;("list|select", format, ...)
```lua
local results = context.blob("list", "id>? and typeid=?", 40, 2)
for k,v in ipairs(results) do
    print(v.id)
end
```
### delete
context.&lt;tablename&gt;("delete|remove", format, ...)
or
row:delete() or row:remove()
```lua
context.blob("delete", "id=? and typeid=?", 40, 2)
```

### SQL
context.&lt;select|update|delete|insert&gt;(sql, ...)
```lua
local results = context.select("select * from aa,bb where aa.id=bb.id and aa.cc=?", 22)
context.update("update aa where cc=?", 22)
```