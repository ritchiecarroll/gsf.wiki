# TemporalMeasurement Constructor (IMeasurement, Double, Double)
 

Constructs a new <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TemporalMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**VB**<br />
``` VB
Public Sub New ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	lagTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	leadTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
TemporalMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**F#**<br />
``` F#
new : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> TemporalMeasurement
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.TemporalMeasurement = function(measurement, lagTime, leadTime);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Source <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>lagTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Past time deviation tolerance, in seconds - this becomes the amount of time to wait before publishing begins.</dd><dt>leadTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Future time deviation tolerance, in seconds - this becomes the tolerated +/- accuracy of the local clock to real-time.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement Class</a><br /><a href="Overload_GSF_TimeSeries_TemporalMeasurement__ctor">TemporalMeasurement Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />