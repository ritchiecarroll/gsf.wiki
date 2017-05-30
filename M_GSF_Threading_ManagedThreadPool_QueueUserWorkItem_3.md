# ManagedThreadPool.QueueUserWorkItem Method (ParameterizedThreadStart, Object)
 

Queues a work item for processing on the managed thread pool

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_ManagedThread">ManagedThread</a> QueueUserWorkItem(
	<a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a> callback,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> state
)
```

**VB**<br />
``` VB
Public Shared Function QueueUserWorkItem ( 
	callback As <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a>,
	state As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>^ QueueUserWorkItem(
	<a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a>^ callback, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ state
)
```

**F#**<br />
``` F#
static member QueueUserWorkItem : 
        callback : <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a> * 
        state : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="T_GSF_Threading_ManagedThread">ManagedThread</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThreadPool.QueueUserWorkItem = function(callback, state);
```


#### Parameters
&nbsp;<dl><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">System.Threading.ParameterizedThreadStart</a><br />A WaitCallback representing the method to execute.</dd><dt>state</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object containing data to be used by the method.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_ManagedThread">ManagedThread</a><br />Reference to queued thread

## Remarks
This differs from the normal thread pool QueueUserWorkItem function in that it does not return a success value determing if item was queued, but rather a reference to to the managed thread that was actually placed on the queue.

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThreadPool">ManagedThreadPool Class</a><br /><a href="Overload_GSF_Threading_ManagedThreadPool_QueueUserWorkItem">QueueUserWorkItem Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />