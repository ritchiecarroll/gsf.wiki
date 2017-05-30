# ProcessQueue(*T*).Flush Method 
 

Blocks the current thread, if the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is active (i.e., user has called "Start" method), until all items in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> are processed, and then stops the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Flush()
```

**VB**<br />
``` VB
Public Overridable Sub Flush
```

**C++**<br />
``` C++
public:
virtual void Flush()
```

**F#**<br />
``` F#
abstract Flush : unit -> unit 
override Flush : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Flush();
```


## Remarks

Begins processing items as quickly as possible, regardless of currently defined process interval, until all items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> have been processed. Stops the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> when this function ends. This method is typically called on shutdown to make sure any remaining queued items get processed before the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is destructed.

It is possible for items to be added to the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> while the flush is executing. The flush will continue to process items as quickly as possible until the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is empty. Unless the user stops queuing items to be processed, the flush call may never return (not a happy situation on shutdown). For this reason, during this function call, requeuing of items on exception or process timeout is temporarily disabled.

The <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> does not clear queue prior to destruction. If the user fails to call this method before the class is destructed, there may be items that remain unprocessed in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />