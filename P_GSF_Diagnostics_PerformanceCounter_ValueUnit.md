# PerformanceCounter.ValueUnit Property 
 

Gets or sets the measurement unit of <a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a> and <a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a>

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ValueUnit { get; set; }
```

**VB**<br />
``` VB
Public Property ValueUnit As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ValueUnit {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member ValueUnit : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ValueUnit();
function set_ValueUnit(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />