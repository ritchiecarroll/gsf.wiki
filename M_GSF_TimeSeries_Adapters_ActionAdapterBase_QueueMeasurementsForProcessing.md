# ActionAdapterBase.QueueMeasurementsForProcessing Method 
 

Queues a collection of measurements for processing. Measurements are automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void QueueMeasurementsForProcessing(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> measurements
)
```

**VB**<br />
``` VB
Public Overridable Sub QueueMeasurementsForProcessing ( 
	measurements As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
)
```

**C++**<br />
``` C++
public:
virtual void QueueMeasurementsForProcessing(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ measurements
)
```

**F#**<br />
``` F#
abstract QueueMeasurementsForProcessing : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
override QueueMeasurementsForProcessing : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function QueueMeasurementsForProcessing(measurements);
```


#### Parameters
&nbsp;<dl><dt>measurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />Collection of measurements to queue for processing.</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Adapters_IActionAdapter_QueueMeasurementsForProcessing">IActionAdapter.QueueMeasurementsForProcessing(IEnumerable(IMeasurement))</a><br />

## Remarks
Measurements are filtered against the defined <a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_InputMeasurementKeys">InputMeasurementKeys</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />