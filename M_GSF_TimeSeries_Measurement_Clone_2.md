# Measurement.Clone Method (IMeasurement, Double, Ticks)
 

Creates a copy of the specified measurement using a new value and timestamp.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Measurement">Measurement</a> Clone(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurementToClone,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value,
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Shared Function Clone ( 
	measurementToClone As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_Measurement">Measurement</a>^ Clone(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurementToClone, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
static member Clone : 
        measurementToClone : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> <a href="T_GSF_TimeSeries_Measurement">Measurement</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Measurement.Clone = function(measurementToClone, value, timestamp);
```


#### Parameters
&nbsp;<dl><dt>measurementToClone</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Specified measurement to clone.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />New value for cloned measurement.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />New timestamp, in ticks, for cloned measurement.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Measurement">Measurement</a><br />A copy of the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> object.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="Overload_GSF_TimeSeries_Measurement_Clone">Clone Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />