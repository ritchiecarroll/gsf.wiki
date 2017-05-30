# TemporalMeasurement.GetValue Method 
 

Gets numeric value of this <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>, constrained within specified ticks.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetValue(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Function GetValue ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetValue(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
member GetValue : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function GetValue(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp, in ticks, used to constrain <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> (typically set to real-time, i.e. "now").</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Raw value of this measurement (i.e., value that is not offset by adder and multiplier).

## Remarks

Operation will return NaN if ticks are outside of time deviation tolerances.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />