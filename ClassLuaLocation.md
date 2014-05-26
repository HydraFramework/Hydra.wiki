<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td>name</td><td>parameters</td><td>return value</td><td>description</td></tr>
<tr><td>distanceFromLocation</td><td>location:[[ LuaLocation | ClassLuaLocation ]]</td><td>meters:float</td><td>Returns the lateral distance between two locations.</td></tr>
<tr><td>getCoordinate</td><td>void</td><td>latitude:float, longitude:float</td><td>Returns the coordinate of the current location.</td></tr>
</tbody>
</table>
<!--
|| name || parameters || return value || description ||
|| distanceFromLocation || location:[[ LuaLocation | ClassLuaLocation ]] || meters:float || Returns the lateral distance between two locations. ||
|| getCoordinate || void || latitude:float, longitude:float || Returns the coordinate of the current location. ||
-->

Attributes(r readonly,w writeonly,rw readwrite)
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td>name</td><td>RW</td><td>description</td></tr>
<tr><td>timestamp:float</td><td>r</td><td>the timestamp when this location was determined.</td></tr>
<tr><td>altitude:float</td><td>r</td><td>Returns the altitude of the location. Can be positive (above sea level) or negative (below sea level).</td></tr>
<tr><td>course:float</td><td>r</td><td>Returns the course of the location in degrees true North. Negative if course is invalid. 0.0 - 359.9 degrees, 0 being true North</td></tr>
<tr><td>speed:float</td><td>r</td><td>the speed of the location in m/s. Negative if speed is invalid.</td></tr>
</tbody>
</table>
<!--
|| name || RW || description ||
|| timestamp:float || r || the timestamp when this location was determined. ||
|| altitude:float || r || Returns the altitude of the location. Can be positive (above sea level) or negative (below sea level). ||
|| course:float || r || Returns the course of the location in degrees true North. Negative if course is invalid. 0.0 - 359.9 degrees, 0 being true North ||
|| speed:float || r || the speed of the location in m/s. Negative if speed is invalid. ||
-->