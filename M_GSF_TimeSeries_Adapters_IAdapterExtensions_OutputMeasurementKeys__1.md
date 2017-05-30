# IAdapterExtensions.OutputMeasurementKeys(*T*) Method (IEnumerable(*T*))
 

Gets a distinct list of output measurement keys for all of the provided adapters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] OutputMeasurementKeys<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> adapters
)
where T : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function OutputMeasurementKeys(Of T As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>) ( 
	adapters As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
static array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ OutputMeasurementKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ adapters
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member OutputMeasurementKeys : 
        adapters : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]  when 'T : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>adapters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />Source <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> enumeration.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]<br />Distinct list of output measurement keys for all of the provided adapters.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_IAdapterExtensions_OutputMeasurementKeys">OutputMeasurementKeys Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />