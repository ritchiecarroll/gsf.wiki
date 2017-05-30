# ChartExtensions.ConvertToImageStream Method 
 

Saves the chart to a memory stream using the given image *format* and returns the stream, ready for reading.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> ConvertToImageStream(
	this <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a> chart,
	<a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a> format = <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a>.Png
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ConvertToImageStream ( 
	chart As <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>,
	Optional format As <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a> = <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a>.Png
) As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ ConvertToImageStream(
	<a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>^ chart, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a> format = <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a>::Png
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ConvertToImageStream : 
        chart : <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a> * 
        ?format : <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a> 
(* Defaults:
        let _format = defaultArg format <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">ChartImageFormat</a>.Png
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ChartExtensions.ConvertToImageStream = function(chart, format);
```


#### Parameters
&nbsp;<dl><dt>chart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">System.Windows.Forms.DataVisualization.Charting.Chart</a><br />The chart to be saved to the stream.</dd><dt>format (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd467981" target="_blank">System.Windows.Forms.DataVisualization.Charting.ChartImageFormat</a><br />The format to used to save the image.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The stream containing the chart as an image.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_ChartExtensions">ChartExtensions Class</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />