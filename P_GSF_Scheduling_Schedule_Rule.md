# Schedule.Rule Property 
 

Gets or sets the rule of the <a href="T_GSF_Scheduling_Schedule">Schedule</a> defined in UNIX crontab syntax.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Rule { get; set; }
```

**VB**<br />
``` VB
Public Property Rule As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Rule {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member Rule : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Rule();
function set_Rule(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is null or empty string.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The number of <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> in the rule is not exactly 5.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Scheduling_Schedule">Schedule Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />