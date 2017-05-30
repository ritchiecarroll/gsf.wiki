# Alarm.Hysteresis Property 
 

Gets or sets the hysteresis used when clearing alarms. This value is only relevant in greater than (or equal) and less than (or equal) operations.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> Hysteresis { get; set; }
```

**VB**<br />
``` VB
Public Property Hysteresis As <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> Hysteresis {
	<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> value);
}
```

**F#**<br />
``` F#
member Hysteresis : <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Hysteresis();
function set_Hysteresis(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)

## Remarks

The hysteresis is an offset that provides padding between the point at which the alarm is raised and the point at which the alarm is cleared. For example, in the case of the <a href="T_GSF_TimeSeries_AlarmOperation">GreaterOrEqual</a> operation:
&nbsp;<ul><li>Raised: `value >= SetPoint`</li><li>Cleared: `value < SetPoint - Hysteresis`</li></ul>&nbsp;
The direction of the offset depends on whether the operation is greater than (or equal) or less than (or equal). The hysteresis must be greater than zero.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Alarm">Alarm Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />