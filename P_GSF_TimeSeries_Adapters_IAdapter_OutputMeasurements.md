# IAdapter.OutputMeasurements Property 
 

Gets or sets output measurements that the adapter will produce, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] OutputMeasurements { get; set; }
```

**VB**<br />
``` VB
Property OutputMeasurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
	Get
	Set
```

**C++**<br />
``` C++
property array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ OutputMeasurements {
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ value);
}
```

**F#**<br />
``` F#
abstract OutputMeasurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_OutputMeasurements();
function set_OutputMeasurements(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />