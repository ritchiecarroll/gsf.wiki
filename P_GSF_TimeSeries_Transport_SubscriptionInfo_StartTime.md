# SubscriptionInfo.StartTime Property 
 

Gets or sets the start time of the requested temporal session for streaming historic data.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> StartTime { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property StartTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ StartTime {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
abstract StartTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
override StartTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_StartTime();
function set_StartTime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks

When the StartTime or <a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a> temporal processing constraints are defined (i.e., not `null`), this specifies the start and stop time over which the subscriber session will process data. Passing in `null` for the StartTime and <a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a> specifies the the subscriber session will process data in standard, i.e., real-time, operation.

Both the StartTime and <a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a> parameters can be specified in one of the following formats:
&nbsp;<table><tr><th>Time Format</th><th>Format Description</th></tr><tr><td>12-30-2000 23:59:59.033</td><td>Absolute date and time.</td></tr><tr><td>*</td><td>Evaluates to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-20s</td><td>Evaluates to 20 seconds before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-10m</td><td>Evaluates to 10 minutes before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1h</td><td>Evaluates to 1 hour before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1d</td><td>Evaluates to 1 day before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />