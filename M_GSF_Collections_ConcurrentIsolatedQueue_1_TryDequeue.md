# ConcurrentIsolatedQueue(*T*).TryDequeue Method 
 

Attempts to dequeue the specified item from the <a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T)</a>. This method is NOT thread safe.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryDequeue(
	out T item
)
```

**VB**<br />
``` VB
Public Function TryDequeue ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryDequeue(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] T% item
)
```

**F#**<br />
``` F#
member TryDequeue : 
        item : 'T byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryDequeue(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">*T*</a><br />an output for the item</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Collections.ConcurrentIsolatedQueue`1.TryDequeue(`0@)"\]

## Remarks
During a race condition, the queue might not be completely empty when TryDequeue returns false. Instead this method returns false rather than blocking and waiting on the race condition to satisfy.

## See Also


#### Reference
<a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />