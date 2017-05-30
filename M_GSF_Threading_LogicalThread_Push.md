# LogicalThread.Push Method (Action)
 

Pushes an action to the logical thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Push(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action
)
```

**VB**<br />
``` VB
Public Sub Push ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
)
```

**C++**<br />
``` C++
public:
void Push(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action
)
```

**F#**<br />
``` F#
member Push : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Push(action);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed on this thread.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThread">LogicalThread Class</a><br /><a href="Overload_GSF_Threading_LogicalThread_Push">Push Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />