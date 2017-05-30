# Measurement.AverageAngleValueFilter Method 
 

Calculates an average of the specified sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> phase angle values.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AverageAngleValueFilter(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> source
)
```

**VB**<br />
``` VB
Public Shared Function AverageAngleValueFilter ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AverageAngleValueFilter(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ source
)
```

**F#**<br />
``` F#
static member AverageAngleValueFilter : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Measurement.AverageAngleValueFilter = function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />Sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values over which to run calculation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Average of the specified sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> phase angle values.

## Remarks
Phase angles wrap, so this algorithm takes the wrapping into account when calculating the average.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />