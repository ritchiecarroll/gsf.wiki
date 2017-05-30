# IMeasurementExtensions.GetSignalType Method 
 

Gets a unique (run-time only) signal type ID for the given *measurement* useful for sorting.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetSignalType(
	this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> dataSource
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetSignalType ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	dataSource As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetSignalType(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ dataSource
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetSignalType : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        dataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IMeasurementExtensions.GetSignalType = function(measurement, dataSource);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br /><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to obtain signal type for.</dd><dt>dataSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> that contains measurement metadata.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Unique (run-time only) signal type ID for the given *measurement*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />