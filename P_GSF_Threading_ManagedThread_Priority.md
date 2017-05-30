# ManagedThread.Priority Property 
 

Gets or sets a value indicating the scheduling priority of a thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> Priority { get; set; }
```

**VB**<br />
``` VB
Public Property Priority As <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> Priority {
	<a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> value);
}
```

**F#**<br />
``` F#
member Priority : <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Priority();
function set_Priority(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a><br />One of the ThreadPriority values. The default value is Normal.

## Remarks
Changing of this value is only available to standard threads - you can't change the priorty of queued threads since they are already allocated and owned by the .NET thread pool.

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />