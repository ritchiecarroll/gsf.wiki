# FacileActionAdapterBase.UseLocalClockAsRealTime Property 
 

Gets or sets flag that determines whether or not to use the local clock time as real time.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseLocalClockAsRealTime { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property UseLocalClockAsRealTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseLocalClockAsRealTime {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract UseLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override UseLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_UseLocalClockAsRealTime();
function set_UseLocalClockAsRealTime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Use your local system clock as real time only if the time is locally GPS-synchronized, or if the measurement values being sorted were not measured relative to a GPS-synchronized clock. Turn this off if the class is intended to process historical data.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />