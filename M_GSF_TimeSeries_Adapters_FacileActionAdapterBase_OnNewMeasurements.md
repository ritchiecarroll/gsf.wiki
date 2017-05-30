# FacileActionAdapterBase.OnNewMeasurements Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_FacileActionAdapterBase_NewMeasurements">NewMeasurements</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnNewMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> measurements
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnNewMeasurements ( 
	measurements As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnNewMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ measurements
)
```

**F#**<br />
``` F#
abstract OnNewMeasurements : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
override OnNewMeasurements : 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnNewMeasurements(measurements);
```


#### Parameters
&nbsp;<dl><dt>measurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />\[Missing <param name="measurements"/> documentation for "M:GSF.TimeSeries.Adapters.FacileActionAdapterBase.OnNewMeasurements(System.Collections.Generic.ICollection{GSF.TimeSeries.IMeasurement})"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />