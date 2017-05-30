# LogicalThreadOperation.Priority Property 
 

Gets or sets default priority for logical thread operation.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Priority { get; set; }
```

**VB**<br />
``` VB
Public Property Priority As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Priority {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member Priority : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Priority();
function set_Priority(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*value* is outside the range between 1 and <a href="P_GSF_Threading_LogicalThread_PriorityLevels">PriorityLevels</a>.</td></tr></table>

## Remarks
Updates to default priority will only take effect during next <a href="M_GSF_Threading_LogicalThread_Push_1">Push(Int32, Action)</a> call.

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />