# IActionAdapter.RequestedInputMeasurementKeys Property 
 

Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] RequestedInputMeasurementKeys { get; set; }
```

**VB**<br />
``` VB
Property RequestedInputMeasurementKeys As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
	Get
	Set
```

**C++**<br />
``` C++
property array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ RequestedInputMeasurementKeys {
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ value);
}
```

**F#**<br />
``` F#
abstract RequestedInputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_RequestedInputMeasurementKeys();
function set_RequestedInputMeasurementKeys(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />