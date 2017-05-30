# DataGapRecoverer.MinimumRecoverySpan Property 
 

Gets to sets the minimum time span, in seconds, for which a data recovery will be attempted. Set to zero for no minimum.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Time">Time</a> MinimumRecoverySpan { get; set; }
```

**VB**<br />
``` VB
Public Property MinimumRecoverySpan As <a href="T_GSF_Units_Time">Time</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Units_Time">Time</a> MinimumRecoverySpan {
	<a href="T_GSF_Units_Time">Time</a> get ();
	void set (<a href="T_GSF_Units_Time">Time</a> value);
}
```

**F#**<br />
``` F#
member MinimumRecoverySpan : <a href="T_GSF_Units_Time">Time</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MinimumRecoverySpan();
function set_MinimumRecoverySpan(value);
```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Value cannot be a negative number.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />