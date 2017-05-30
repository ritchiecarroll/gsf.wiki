# DataGapRecoverer.MaximumRecoverySpan Property 
 

Gets to sets the maximum time span, in seconds, for which a data recovery will be attempted. Set to <a href="http://msdn2.microsoft.com/en-us/library/t4y9zzec" target="_blank">MaxValue</a> for no maximum.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Time">Time</a> MaximumRecoverySpan { get; set; }
```

**VB**<br />
``` VB
Public Property MaximumRecoverySpan As <a href="T_GSF_Units_Time">Time</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Units_Time">Time</a> MaximumRecoverySpan {
	<a href="T_GSF_Units_Time">Time</a> get ();
	void set (<a href="T_GSF_Units_Time">Time</a> value);
}
```

**F#**<br />
``` F#
member MaximumRecoverySpan : <a href="T_GSF_Units_Time">Time</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MaximumRecoverySpan();
function set_MaximumRecoverySpan(value);
```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Value cannot be zero or a negative number.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />