# ConcentratorBase.MillisecondsFromRealTime Method 
 

Returns the deviation, in milliseconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MillisecondsFromRealTime(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Function MillisecondsFromRealTime ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MillisecondsFromRealTime(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
member MillisecondsFromRealTime : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function MillisecondsFromRealTime(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp to calculate distance from real-time.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value indicating the deviation in milliseconds.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />