# IMeasurementExtensions.TimestampQualityIsGood Method 
 

Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadTime</a> is not set.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TimestampQualityIsGood(
	this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function TimestampQualityIsGood ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TimestampQualityIsGood(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TimestampQualityIsGood : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IMeasurementExtensions.TimestampQualityIsGood = function(measurement);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br /><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> instance to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadTime</a> is not set.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />