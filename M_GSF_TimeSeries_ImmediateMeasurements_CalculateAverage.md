# ImmediateMeasurements.CalculateAverage Method 
 

Calculates an average of all measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateAverage(
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Function CalculateAverage ( 
	ByRef count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> CalculateAverage(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% count
)
```

**F#**<br />
``` F#
member CalculateAverage : 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function CalculateAverage(count);
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value to get the count of values averaged.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value representing the average of the measurements.

## Remarks
This is only useful if all measurements represent the same type of measurement.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />