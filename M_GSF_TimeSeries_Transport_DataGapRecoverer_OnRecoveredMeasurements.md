# DataGapRecoverer.OnRecoveredMeasurements Method 
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveredMeasurements">RecoveredMeasurements</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnRecoveredMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> measurements
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnRecoveredMeasurements ( 
	measurements As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnRecoveredMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ measurements
)
```

**F#**<br />
``` F#
abstract OnRecoveredMeasurements : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
override OnRecoveredMeasurements : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnRecoveredMeasurements(measurements);
```


#### Parameters
&nbsp;<dl><dt>measurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />\[Missing <param name="measurements"/> documentation for "M:GSF.TimeSeries.Transport.DataGapRecoverer.OnRecoveredMeasurements(System.Collections.Generic.ICollection{GSF.TimeSeries.IMeasurement})"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />