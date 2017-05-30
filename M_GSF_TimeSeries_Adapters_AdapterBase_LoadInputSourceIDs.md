# AdapterBase.LoadInputSourceIDs Method 
 

Loads an <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> or <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> instance's input measurement keys from a specific set of source ID's.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void LoadInputSourceIDs(
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> measurementTable = "ActiveMeasurements"
)
```

**VB**<br />
``` VB
Public Shared Sub LoadInputSourceIDs ( 
	adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>,
	Optional measurementTable As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "ActiveMeasurements"
)
```

**C++**<br />
``` C++
public:
static void LoadInputSourceIDs(
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^ adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ measurementTable = L"ActiveMeasurements"
)
```

**F#**<br />
``` F#
static member LoadInputSourceIDs : 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> * 
        ?measurementTable : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _measurementTable = defaultArg measurementTable "ActiveMeasurements"
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.AdapterBase.LoadInputSourceIDs = function(adapter, measurementTable);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a><br /><a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> to load input measurement keys for.</dd><dt>measurementTable (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Measurement table name used to load input source ID's.</dd></dl>

## Remarks
Any existing input measurement keys will be distinctly merged with those associated with specified source ID's.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />