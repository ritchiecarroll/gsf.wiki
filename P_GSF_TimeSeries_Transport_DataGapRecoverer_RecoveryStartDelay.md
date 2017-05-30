# DataGapRecoverer.RecoveryStartDelay Property 
 

Gets or sets the minimum time delay, in seconds, to wait before starting the data recovery for an <a href="T_GSF_IO_Outage">Outage</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Time">Time</a> RecoveryStartDelay { get; set; }
```

**VB**<br />
``` VB
Public Property RecoveryStartDelay As <a href="T_GSF_Units_Time">Time</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Units_Time">Time</a> RecoveryStartDelay {
	<a href="T_GSF_Units_Time">Time</a> get ();
	void set (<a href="T_GSF_Units_Time">Time</a> value);
}
```

**F#**<br />
``` F#
member RecoveryStartDelay : <a href="T_GSF_Units_Time">Time</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_RecoveryStartDelay();
function set_RecoveryStartDelay(value);
```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Value cannot be a negative number.</td></tr></table>

## Remarks

For some archiving systems it may take a few seconds for data to make it to disk and therefore be readily available for a temporal subscription query. The RecoveryStartDelay should be adjusted based on the nature of the system used to archive data. If the archival system makes data immediately available because of internal caching or other means, this value can be zero.

Use of this value depends on the local clock, as such the value should be increased by the uncertainty of accuracy of the local clock. For example, if it is know that the local clock floats +/-5 seconds from real-time, then increase the desired value of the RecoveryStartDelay by 5 seconds.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />