# MeasurementValueFilterFunction Delegate
 

Method signature for function used to apply a value filter over a sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MeasurementValueFilterFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> source
)
```

**VB**<br />
``` VB
Public Delegate Function MeasurementValueFilterFunction ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MeasurementValueFilterFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ source
)
```

**F#**<br />
``` F#
type MeasurementValueFilterFunction = 
    delegate of 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>
```

**JavaScript**<br />
``` JavaScript
function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />Sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values over which to apply filter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Result of filter applied to sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />