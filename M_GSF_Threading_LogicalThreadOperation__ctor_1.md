# LogicalThreadOperation Constructor (LogicalThread, Action, Int32, Boolean)
 

Creates a new instance of the <a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogicalThreadOperation(
	<a href="T_GSF_Threading_LogicalThread">LogicalThread</a> thread,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoRunIfPending = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	thread As <a href="T_GSF_Threading_LogicalThread">LogicalThread</a>,
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	priority As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional autoRunIfPending As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
public:
LogicalThreadOperation(
	<a href="T_GSF_Threading_LogicalThread">LogicalThread</a>^ thread, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoRunIfPending = true
)
```

**F#**<br />
``` F#
new : 
        thread : <a href="T_GSF_Threading_LogicalThread">LogicalThread</a> * 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        priority : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?autoRunIfPending : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _autoRunIfPending = defaultArg autoRunIfPending true
*)
-> LogicalThreadOperation
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.LogicalThreadOperation = function(thread, action, priority, autoRunIfPending);
```


#### Parameters
&nbsp;<dl><dt>thread</dt><dd>Type: <a href="T_GSF_Threading_LogicalThread">GSF.Threading.LogicalThread</a><br />The thread on which to execute the operation's action.</dd><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed.</dd><dt>priority</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The priority with which the action should be executed on the logical thread.</dd><dt>autoRunIfPending (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to execute <a href="M_GSF_Threading_LogicalThreadOperation_RunIfPending">RunIfPending()</a> automatically; otherwise, set to `false` for user controlled call timing.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*priority* is outside the range between 1 and <a href="P_GSF_Threading_LogicalThread_PriorityLevels">PriorityLevels</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="Overload_GSF_Threading_LogicalThreadOperation__ctor">LogicalThreadOperation Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />