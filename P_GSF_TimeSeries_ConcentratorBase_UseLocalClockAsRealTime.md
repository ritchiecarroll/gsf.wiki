# ConcentratorBase.UseLocalClockAsRealTime Property 
 

Gets or sets flag that determines whether or not to use the local clock time as real-time.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseLocalClockAsRealTime { get; set; }
```

**VB**<br />
``` VB
Public Property UseLocalClockAsRealTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseLocalClockAsRealTime {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member UseLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseLocalClockAsRealTime();
function set_UseLocalClockAsRealTime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

Use your local system clock as real-time only if the time is locally GPS-synchronized, or if the measurement values being sorted were not measured relative to a GPS-synchronized clock.

If <a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a> is `true`, UseLocalClockAsRealTime will always be set to `true`, even if you try to set it to `false`.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />