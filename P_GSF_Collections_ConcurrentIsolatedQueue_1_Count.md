# ConcurrentIsolatedQueue(*T*).Count Property 
 

The number of elements in the queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Count { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Count {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
member Count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Count();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Note: Due to the nature of concurrency. This is a representative number. and does not mean the exact number of items in the queue unless both Enqueue and Dequeue are not currently processing.

## See Also


#### Reference
<a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />