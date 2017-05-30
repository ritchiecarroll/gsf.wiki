# InputAdapterBase.InputMeasurementKeys Property 
 

Gets or sets primary keys of input measurements the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> expects, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] InputMeasurementKeys { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property InputMeasurementKeys As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ InputMeasurementKeys {
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ value);
}
```

**F#**<br />
``` F#
abstract InputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
override InputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_InputMeasurementKeys();
function set_InputMeasurementKeys(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">IAdapter.InputMeasurementKeys</a><br />

## Remarks
Redefined to hide attributes defined in the base class.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />