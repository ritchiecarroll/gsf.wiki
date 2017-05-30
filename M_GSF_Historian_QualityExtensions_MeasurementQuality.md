# QualityExtensions.MeasurementQuality Method 
 

Gets a <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> value from a <a href="T_GSF_Historian_Quality">Quality</a> value.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> MeasurementQuality(
	this <a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function MeasurementQuality ( 
	quality As <a href="T_GSF_Historian_Quality">Quality</a>
) As <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> MeasurementQuality(
	<a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member MeasurementQuality : 
        quality : <a href="T_GSF_Historian_Quality">Quality</a> -> <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.QualityExtensions.MeasurementQuality = function(quality);
```


#### Parameters
&nbsp;<dl><dt>quality</dt><dd>Type: <a href="T_GSF_Historian_Quality">GSF.Historian.Quality</a><br /><a href="T_GSF_Historian_Quality">Quality</a> value to interpret.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a><br /><a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> value from a <a href="T_GSF_Historian_Quality">Quality</a> value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Historian_Quality">Quality</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_QualityExtensions">QualityExtensions Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />