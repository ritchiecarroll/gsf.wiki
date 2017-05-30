# FacileActionAdapterBase.RealTime Property 
 

Gets the the most accurate time value that is available. If <a href="P_GSF_TimeSeries_Adapters_FacileActionAdapterBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a> = `true`, then this function will return <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>. Otherwise, this function will return the timestamp of the most recent measurement.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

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

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />