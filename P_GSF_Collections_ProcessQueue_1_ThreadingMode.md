# ProcessQueue(*T*).ThreadingMode Property 
 

Gets the current <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., synchronous or asynchronous).

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> ThreadingMode { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property ThreadingMode As <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> ThreadingMode {
	<a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> get ();
}
```

**F#**<br />
``` F#
abstract ThreadingMode : <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> with get
override ThreadingMode : <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ThreadingMode();

```


#### Property Value
Type: <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a>

## Remarks

The maximum number of processing threads determines the <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a>.

If the maximum threads are set to one, item processing will be synchronous (i.e., ThreadingMode = Synchronous).

If the maximum threads are more than one, item processing will be asynchronous (i.e., ThreadingMode = Asynchronous).

Note that for asynchronous <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, the processing interval will control how many threads are spawned at once. If items are processed faster than the specified processing interval, only one process thread will ever be spawned at a time. To ensure multiple threads are utilized to <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> items, lower the process interval (minimum process interval is 1 millisecond).


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />