# ManagedThread Constructor (ContextCallback, ExecutionContext)
 

Initializes a new instance of the ManagedThread class, specifying a delegate that allows an object to be passed to the thread when the thread is started and allowing the user to specify an alternate execution context for the thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ManagedThread(
	<a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">ContextCallback</a> callback,
	<a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">ExecutionContext</a> ctx
)
```

**VB**<br />
``` VB
Public Sub New ( 
	callback As <a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">ContextCallback</a>,
	ctx As <a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">ExecutionContext</a>
)
```

**C++**<br />
``` C++
public:
ManagedThread(
	<a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">ContextCallback</a>^ callback, 
	<a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">ExecutionContext</a>^ ctx
)
```

**F#**<br />
``` F#
new : 
        callback : <a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">ContextCallback</a> * 
        ctx : <a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">ExecutionContext</a> -> ManagedThread
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThread = function(callback, ctx);
```


#### Parameters
&nbsp;<dl><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">System.Threading.ContextCallback</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/9ba0safw" target="_blank">ContextCallback</a> delgate to execute.</dd><dt>ctx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">System.Threading.ExecutionContext</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/h84136b2" target="_blank">ExecutionContext</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="Overload_GSF_Threading_ManagedThread__ctor">ManagedThread Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />