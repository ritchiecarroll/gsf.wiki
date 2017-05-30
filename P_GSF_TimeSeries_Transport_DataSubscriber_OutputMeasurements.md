# DataSubscriber.OutputMeasurements Property 
 

Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> will produce, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] OutputMeasurements { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property OutputMeasurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ OutputMeasurements {
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get () override;
	void set (array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ value) override;
}
```

**F#**<br />
``` F#
abstract OutputMeasurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] with get, set
override OutputMeasurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_OutputMeasurements();
function set_OutputMeasurements(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">IAdapter.OutputMeasurements</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />