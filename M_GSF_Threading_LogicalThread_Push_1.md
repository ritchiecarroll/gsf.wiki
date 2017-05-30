# LogicalThread.Push Method (Int32, Action)
 

Pushes an action to the logical thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Push(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action
)
```

**VB**<br />
``` VB
Public Sub Push ( 
	priority As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
)
```

**C++**<br />
``` C++
public:
void Push(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action
)
```

**F#**<br />
``` F#
member Push : 
        priority : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Push(priority, action);
```


#### Parameters
&nbsp;<dl><dt>priority</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The priority the action should be given when executing actions on the thread (higher numbers have higher priority).</dd><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed on this thread.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*priority* is outside the range between 1 and <a href="P_GSF_Threading_LogicalThread_PriorityLevels">PriorityLevels</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThread">LogicalThread Class</a><br /><a href="Overload_GSF_Threading_LogicalThread_Push">Push Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />