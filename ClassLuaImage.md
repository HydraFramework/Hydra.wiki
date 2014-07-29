Method
------------------------------------------------------
<table class="table table-bordered table-striped table-condensed">
<tbody>
<tr><td><em>name</em></td><td><em>description</em></td></tr>
<tr><td>getBase64String():String</td><td>get image base64 encoding string. jpeg.</td></tr>
<tr><td>getPNGData():bytearray</td><td>get png encoded data.</td></tr>
<tr><td>getJPEGData(compress:float):bytearray</td><td>get jpeg encoded data.</td></tr>
<tr><td>getSize():PackedArray</td><td>get image’s size, return 2 value: width, height.</td></tr>
<tr><td>scale(width:int, height:int):[[LuaImage|ClassLuaImage]]</td><td>scale image with width,height</td></tr>
<tr><td>crop(x:int, y:int, width:int, height:int):[[LuaImage|ClassLuaImage]]</td><td>crop image with x,y,width,height</td></tr>
<tr><td>mask(img:[[LuaImage|ClassLuaImage]]):[[LuaImage|ClassLuaImage]]</td><td>mask image with some mask image.</td></tr>
<tr><td>save(path:String, format:String):boolean</td><td>save image in disk, format can be png or jpeg.</td></tr>
<tr><td>getThumbnail():[[LuaImage|ClassLuaImage]]</td><td>get thumbnail image. (Photo)</td></tr>
<tr><td>getFullScreenImage():[[LuaImage|ClassLuaImage]]</td><td>get image with screen size. (Photo)</td></tr>
<tr><td>getFullResolutionImage():[[LuaImage|ClassLuaImage]]</td><td>get image full size. (Photo)</td></tr>
</tbody>
</table>
<!--
|| *name* || *description* ||
|| getBase64String():String || get image base64 encoding string. jpeg. ||
|| getPNGData():bytearray || get png encoded data. ||
|| getJPEGData(compress:float):bytearray || get jpeg encoded data. ||
|| getSize():PackedArray || get image’s size, return 2 value: width, height. ||
|| scale(width:int, height:int):[[LuaImage|ClassLuaImage]] || scale image with width,height ||
|| scale(x:int, y:int, width:int, height:int):[[LuaImage|ClassLuaImage]] || crop image with width,height ||
|| mask(ing:[[LuaImage|ClassLuaImage]]):[[LuaImage|ClassLuaImage]] || mask image with some mask image. ||
|| save(path:String, format:String):boolean || save image in disk, format can be png or jpeg. ||
|| getThumbnail():[[LuaImage|ClassLuaImage]] || get thumbnail image. (Photo) ||
|| getFullScreenImage():[[LuaImage|ClassLuaImage]] || get image with screen size. (Photo) ||
|| getFullResolutionImage():[[LuaImage|ClassLuaImage]] || get image full size. (Photo) ||
-->
