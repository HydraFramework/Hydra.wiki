Properties
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>Name</em></td><td><em>Read/Write</em></td><td><em>Description</em></td></tr>
<tr><td>id</td><td>R</td><td>the infoid</td></tr>
<tr><td>url</td><td>RW</td><td>the resource url</td></tr>
<tr><td>path</td><td>R</td><td>Download Path inside download folder.</td></tr>
<tr><td>absolutePath</td><td>R</td><td>Absolute Download Path</td></tr>
<tr><td>status</td><td>R</td><td>Download Status</td></tr>
<tr><td>progress</td><td>R</td><td>Download Progress</td></tr>
</tbody>
</table>
Methods
------------------------------------------------------
<table>
<tbody>
<tr><td><em>Name</em></td><td><em>Description</em></td></tr>
<tr><td>addProgressWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]]</td><td>add watcher to monitor progress changes</td></tr>
<tr><td>addStatusWatcher(func:[[LuaFunction|ClassLuaFunction]]):[[LuaFunctionWatcher|ClassLuaFunctionWatcher]]</td><td>add watcher to monitor status changes</td></tr>
</tbody>
</table>