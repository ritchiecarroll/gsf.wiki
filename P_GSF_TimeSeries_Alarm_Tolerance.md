# Alarm.Tolerance Property 
 

Gets or sets a tolerance window around the <a href="P_GSF_TimeSeries_Alarm_SetPoint">SetPoint</a> to use when comparing against the value of the signal. This value is only relevant for the <a href="T_GSF_TimeSeries_AlarmOperation">Equal</a> and <a href="T_GSF_TimeSeries_AlarmOperation">NotEqual</a> operations.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> Tolerance { get; set; }
```

**VB**<br />
``` VB
Public Property Tolerance As <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> Tolerance {
	<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> value);
}
```

**F#**<br />
``` F#
member Tolerance : <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Tolerance();
function set_Tolerance(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)

## Remarks

The equal and not equal operations are actually internal and external range tests based on the setpoint and the tolerance. The two tests are performed as follows.
&nbsp;<ul><li>Equal: `(value >= SetPoint - Tolerance) && (value <= SetPoint + Tolerance)`</li><li>Not equal: `(value < SetPoint - Tolerance) || (value > SetPoint + Tolerance)`</li></ul>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Alarm">Alarm Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />