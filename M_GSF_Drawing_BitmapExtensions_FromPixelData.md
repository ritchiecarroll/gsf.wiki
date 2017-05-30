# BitmapExtensions.FromPixelData Method 
 

Converts from an array of pixel data to a <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image.

**Namespace:**&nbsp;<a href="N_GSF_Drawing">GSF.Drawing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> FromPixelData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a>[] pixelData
)
```

**VB**<br />
``` VB
Public Shared Function FromPixelData ( 
	width As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	pixelData As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ FromPixelData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>>^ pixelData
)
```

**F#**<br />
``` F#
static member FromPixelData : 
        width : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        pixelData : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Drawing.BitmapExtensions.FromPixelData = function(width, pixelData);
```


#### Parameters
&nbsp;<dl><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The width of the bitmap.</dd><dt>pixelData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a>[]<br />The values of individual pixels in ARGB format.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A bitmap image converted from the pixel data.

## See Also


#### Reference
<a href="T_GSF_Drawing_BitmapExtensions">BitmapExtensions Class</a><br /><a href="N_GSF_Drawing">GSF.Drawing Namespace</a><br />