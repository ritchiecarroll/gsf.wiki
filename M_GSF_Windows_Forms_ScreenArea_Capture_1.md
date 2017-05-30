# ScreenArea.Capture Method (ImageFormat)
 

Performs screen capture over all monitors.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> Capture(
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> imageFormat
)
```

**VB**<br />
``` VB
Public Shared Function Capture ( 
	imageFormat As <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ Capture(
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>^ imageFormat
)
```

**F#**<br />
``` F#
static member Capture : 
        imageFormat : <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ScreenArea.Capture = function(imageFormat);
```


#### Parameters
&nbsp;<dl><dt>imageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">System.Drawing.Imaging.ImageFormat</a><br />Desired <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> for captured <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />Captured screen image over all monitors.

## Remarks
Size captured will be for total width and height of all screens relative to their arrangement. An image square will be created large enough to cover all screens for the capture.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_ScreenArea">ScreenArea Class</a><br /><a href="Overload_GSF_Windows_Forms_ScreenArea_Capture">Capture Overload</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />