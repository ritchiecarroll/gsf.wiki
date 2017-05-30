# ChartExtensions.SetChartSize Method 
 

Sets the size of the chart while also setting the font size of the axes and legend as well as the border width of each of the series.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetChartSize(
	this <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a> chart,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> height,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> fontRatio = 37,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> borderRatio = 480
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub SetChartSize ( 
	chart As <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>,
	width As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	height As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional fontRatio As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 37,
	Optional borderRatio As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 480
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void SetChartSize(
	<a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>^ chart, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> height, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> fontRatio = 37, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> borderRatio = 480
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SetChartSize : 
        chart : <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a> * 
        width : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        height : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?fontRatio : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?borderRatio : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _fontRatio = defaultArg fontRatio 37
        let _borderRatio = defaultArg borderRatio 480
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ChartExtensions.SetChartSize = function(chart, width, height, fontRatio, borderRatio);
```


#### Parameters
&nbsp;<dl><dt>chart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">System.Windows.Forms.DataVisualization.Charting.Chart</a><br />The chart to be resized.</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new width of the chart.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new height of the chart.</dd><dt>fontRatio (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The ratio of chart height to font size.</dd><dt>borderRatio (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The ratio of chart height to border width.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd456391" target="_blank">Chart</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_ChartExtensions">ChartExtensions Class</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />