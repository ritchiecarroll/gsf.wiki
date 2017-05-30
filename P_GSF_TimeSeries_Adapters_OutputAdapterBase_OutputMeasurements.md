# OutputAdapterBase.OutputMeasurements Property 
 

Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> will produce, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] OutputMeasurements { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property OutputMeasurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ OutputMeasurements {
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ value);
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

## Remarks
Redefined to hide attributes defined in the base class.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />