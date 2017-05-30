# ConcentratorBase.RealTime Property 
 

Gets the most accurate time value that is available. If <a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a> = `true`, then this function will return <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>. Otherwise, this function will return the timestamp of the most recent measurement, or <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a> if no measurement timestamps are within time deviation tolerances as specified by the <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> value.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Ticks">Ticks</a> RealTime { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property RealTime As <a href="T_GSF_Ticks">Ticks</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Ticks">Ticks</a> RealTime {
	<a href="T_GSF_Ticks">Ticks</a> get ();
}
```

**F#**<br />
``` F#
member RealTime : <a href="T_GSF_Ticks">Ticks</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_RealTime();

```


#### Property Value
Type: <a href="T_GSF_Ticks">Ticks</a>

## Remarks
Because the measurements being received by remote devices are often measured relative to GPS time, these timestamps are typically more accurate than the local clock. As a result, we can use the latest received timestamp as the best local time measurement we have (ignoring transmission delays); but, even these times can be incorrect so we still have to apply reasonability checks to these times. To do this, we use the local system time and the <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> value to validate the latest measured timestamp. If the newest received measurement timestamp gets too old or creeps too far into the future (both validated + and - against defined lead time property value), we will fall back on local system time. Note that this creates a dependency on a fairly accurate local clock - the smaller the lead time deviation tolerance, the better the needed local clock accuracy. For example, a lead time deviation tolerance of a few seconds might only require keeping the local clock synchronized to an NTP time source; but, a sub-second tolerance would require that the local clock be very close to GPS time.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />