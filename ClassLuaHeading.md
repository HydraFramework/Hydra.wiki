Attributes(r readonly,w writeonly,rw readwrite)
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td>name</td><td>RW</td><td>description</td></tr>
<tr><td>timestamp:float</td><td>r</td><td>Returns a timestamp for when the magnetic heading was determined.</td></tr>
<tr><td>magneticHeading:float</td><td>r</td><td>Represents the direction in degrees, where 0 degrees is magnetic North. The direction is referenced from the top of the device regardless of device orientation as well as the orientation of the user interface.</td></tr>
<tr><td>trueHeading:float</td><td>r</td><td>Represents the direction in degrees, where 0 degrees is true North. The direction is referenced from the top of the device regardless of device orientation as well as the orientation of the user interface.</td></tr>
<tr><td>headingAccuracy:float</td><td>r</td><td>Represents the maximum deviation of where the magnetic heading may differ from the actual geomagnetic heading in degrees. A negative value indicates an invalid heading.</td></tr>
<tr><td>x:float</td><td>r</td><td>Returns a raw value for the geomagnetism measured in the x-axis.</td></tr>
<tr><td>y:float</td><td>r</td><td>Returns a raw value for the geomagnetism measured in the y-axis.</td></tr>
<tr><td>z:float</td><td>r</td><td>Returns a raw value for the geomagnetism measured in the z-axis.</td></tr>
</tbody>
</table>
<!--
|| name || RW || description ||
|| timestamp:float || r || Returns a timestamp for when the magnetic heading was determined. ||
|| magneticHeading:float || r || Represents the direction in degrees, where 0 degrees is magnetic North. The direction is referenced from the top of the device regardless of device orientation as well as the orientation of the user interface. ||
|| trueHeading:float || r || Represents the direction in degrees, where 0 degrees is true North. The direction is referenced from the top of the device regardless of device orientation as well as the orientation of the user interface. ||
|| headingAccuracy:float || r || Represents the maximum deviation of where the magnetic heading may differ from the actual geomagnetic heading in degrees. A negative value indicates an invalid heading. ||
|| x:float || r || Returns a raw value for the geomagnetism measured in the x-axis. ||
|| y:float || r || Returns a raw value for the geomagnetism measured in the y-axis. ||
|| z:float || r || Returns a raw value for the geomagnetism measured in the z-axis. ||
-->