# ScreenArea.Capture Method 
 

Performs screen capture over all monitors.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> Capture()
```

**VB**<br />
``` VB
Public Shared Function Capture As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ Capture()
```

**F#**<br />
``` F#
static member Capture : unit -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ScreenArea.Capture = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />Captured screen image over all monitors.

## Remarks
Size captured will be for total width and height of all screens relative to their arrangement. An image square will be created large enough to cover all screens for the capture.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_ScreenArea">ScreenArea Class</a><br /><a href="Overload_GSF_Windows_Forms_ScreenArea_Capture">Capture Overload</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />