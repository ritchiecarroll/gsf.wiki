# PerformanceCounter.ValueDivisor Property 
 

Gets or sets the divisor to be applied to the <a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a> and <a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a>.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ValueDivisor { get; set; }
```

**VB**<br />
``` VB
Public Property ValueDivisor As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ValueDivisor {
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value);
}
```

**F#**<br />
``` F#
member ValueDivisor : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ValueDivisor();
function set_ValueDivisor(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The value being assigned is not greater than 0.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />