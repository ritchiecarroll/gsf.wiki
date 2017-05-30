# IMeasurementExtensions.SetTagName Method 
 

Sets the tag name for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetTagName(
	this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tagName
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub SetTagName ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	tagName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void SetTagName(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tagName
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SetTagName : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        tagName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IMeasurementExtensions.SetTagName = function(measurement, tagName);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br /><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to create new <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> for.</dd><dt>tagName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New tag name value to assign to measurement's metadata.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />