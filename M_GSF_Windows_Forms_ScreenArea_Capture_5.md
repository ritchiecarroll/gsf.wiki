# ScreenArea.Capture Method (Screen, ImageFormat)
 

Performs screen capture for given <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a> and <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> Capture(
	<a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a> captureScreen,
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> imageFormat
)
```

**VB**<br />
``` VB
Public Shared Function Capture ( 
	captureScreen As <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a>,
	imageFormat As <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ Capture(
	<a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a>^ captureScreen, 
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>^ imageFormat
)
```

**F#**<br />
``` F#
static member Capture : 
        captureScreen : <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a> * 
        imageFormat : <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ScreenArea.Capture = function(captureScreen, imageFormat);
```


#### Parameters
&nbsp;<dl><dt>captureScreen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">System.Windows.Forms.Screen</a><br />Desired <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a> to capture</dd><dt>imageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">System.Drawing.Imaging.ImageFormat</a><br />Desired <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> for captured <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />Captured screen image for given <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a>.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_ScreenArea">ScreenArea Class</a><br /><a href="Overload_GSF_Windows_Forms_ScreenArea_Capture">Capture Overload</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />