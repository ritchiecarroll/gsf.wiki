# ScheduledTask Constructor 
 

Creates a <a href="T_GSF_Threading_ScheduledTask">ScheduledTask</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ScheduledTask(
	<a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a> threadMode = <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a>.ThreadPool,
	<a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> priority = <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a>.Normal,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeOnShutdown = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional threadMode As <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a> = <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a>.ThreadPool,
	Optional priority As <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> = <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a>.Normal,
	Optional disposeOnShutdown As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
ScheduledTask(
	<a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a> threadMode = <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a>::ThreadPool, 
	<a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> priority = <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a>::Normal, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeOnShutdown = false
)
```

**F#**<br />
``` F#
new : 
        ?threadMode : <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a> * 
        ?priority : <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a> * 
        ?disposeOnShutdown : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _threadMode = defaultArg threadMode <a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a>.ThreadPool
        let _priority = defaultArg priority <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">ThreadPriority</a>.Normal
        let _disposeOnShutdown = defaultArg disposeOnShutdown false
*)
-> ScheduledTask
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ScheduledTask = function(threadMode, priority, disposeOnShutdown);
```


#### Parameters
&nbsp;<dl><dt>threadMode (Optional)</dt><dd>Type: <a href="T_GSF_Threading_ThreadingMode">GSF.Threading.ThreadingMode</a><br />The manner in which the scheduled task executes.</dd><dt>priority (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4e2k3ayh" target="_blank">System.Threading.ThreadPriority</a><br />The thread priority to assign if a dedicated thread is used. This is ignored if using the thread-pool.</dd><dt>disposeOnShutdown (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Adds a handler to <a href="T_GSF_Threading_ShutdownHandler">ShutdownHandler</a> that requires this class to be disposed when the application is shutdown. Note: If this object has been garbage collected, this will have no effect.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_ScheduledTask">ScheduledTask Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />