# SynchronizedSubscriptionInfo.TimeResolution Property 
 

Gets or sets the maximum time resolution, in ticks, to use when sorting measurements by timestamps into their proper destination frame.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> TimeResolution { get; set; }
```

**VB**<br />
``` VB
Public Property TimeResolution As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> TimeResolution {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value);
}
```

**F#**<br />
``` F#
member TimeResolution : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_TimeResolution();
function set_TimeResolution(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Remarks
&nbsp;<table><tr><th>Desired maximum resolution</th><th>Value to assign</th></tr><tr><td>Seconds</td><td><a href="T_GSF_Ticks">Ticks</a>.<a href="F_GSF_Ticks_PerSecond">PerSecond</a></td></tr><tr><td>Milliseconds</td><td><a href="T_GSF_Ticks">Ticks</a>.<a href="F_GSF_Ticks_PerMillisecond">PerMillisecond</a></td></tr><tr><td>Microseconds</td><td><a href="T_GSF_Ticks">Ticks</a>.<a href="F_GSF_Ticks_PerMicrosecond">PerMicrosecond</a></td></tr><tr><td>100-Nanoseconds</td><td>0</td></tr></table>&nbsp;
Assigning values less than zero will be set to zero since minimum possible concentrator resolution is one tick (100-nanoseconds). Assigning values values greater than <a href="T_GSF_Ticks">Ticks</a>.<a href="F_GSF_Ticks_PerSecond">PerSecond</a> will be set to <a href="T_GSF_Ticks">Ticks</a>.<a href="F_GSF_Ticks_PerSecond">PerSecond</a> since maximum possible concentrator resolution is one second (i.e., 1 frame per second).

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">SynchronizedSubscriptionInfo Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />