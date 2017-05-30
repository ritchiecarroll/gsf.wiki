# ManagedThread.Abort Method (Object)
 

Raises a ThreadAbortException in the thread on which it is invoked, to begin the process of terminating the thread. Calling this method usually terminates the thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Abort(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> stateInfo
)
```

**VB**<br />
``` VB
Public Sub Abort ( 
	stateInfo As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
void Abort(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ stateInfo
)
```

**F#**<br />
``` F#
member Abort : 
        stateInfo : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Abort(stateInfo);
```


#### Parameters
&nbsp;<dl><dt>stateInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object that contains application-specific information, such as state, which can be used by the thread being aborted.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="Overload_GSF_Threading_ManagedThread_Abort">Abort Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />