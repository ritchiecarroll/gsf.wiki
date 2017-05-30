# IAdapterExtensions.OutputMeasurementKeys Method (IAdapter)
 

Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> output measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] OutputMeasurementKeys(
	this <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> adapter
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function OutputMeasurementKeys ( 
	adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ OutputMeasurementKeys(
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^ adapter
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member OutputMeasurementKeys : 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.IAdapterExtensions.OutputMeasurementKeys = function(adapter);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a><br /><a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> instance output measurements to convert.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]<br /><a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> output measurements.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_IAdapterExtensions_OutputMeasurementKeys">OutputMeasurementKeys Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />