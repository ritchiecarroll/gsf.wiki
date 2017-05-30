# OutputAdapterBase.QueueMeasurementForProcessing Method 
 

Queues a single measurement for processing. Measurement is automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void QueueMeasurementForProcessing(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement
)
```

**VB**<br />
``` VB
Public Overridable Sub QueueMeasurementForProcessing ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
)
```

**C++**<br />
``` C++
public:
virtual void QueueMeasurementForProcessing(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement
)
```

**F#**<br />
``` F#
abstract QueueMeasurementForProcessing : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
override QueueMeasurementForProcessing : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function QueueMeasurementForProcessing(measurement);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Measurement to queue for processing.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />