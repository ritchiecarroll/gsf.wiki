# FacileActionAdapterBase.RequestedInputMeasurementKeys Property 
 

Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] RequestedInputMeasurementKeys { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property RequestedInputMeasurementKeys As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ RequestedInputMeasurementKeys {
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ value);
}
```

**F#**<br />
``` F#
abstract RequestedInputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
override RequestedInputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RequestedInputMeasurementKeys();
function set_RequestedInputMeasurementKeys(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RequestedInputMeasurementKeys">IActionAdapter.RequestedInputMeasurementKeys</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />