# IMeasurementExtensions.SetKey Method 
 

Sets the associated <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetKey(
	this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub SetKey ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void SetKey(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ key
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SetKey : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IMeasurementExtensions.SetKey = function(measurement, key);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br /><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to create new <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> for.</dd><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />New measurement key value to assign to measurement's metadata.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />