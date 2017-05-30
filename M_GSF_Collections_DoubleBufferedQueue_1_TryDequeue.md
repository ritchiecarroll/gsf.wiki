# DoubleBufferedQueue(*T*).TryDequeue Method 
 

Attempts to dequeue a collection of items from the queue and returns the number of items left in the queue after dequeuing.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> TryDequeue(
	out <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T> items
)
```

**VB**<br />
``` VB
Public Function TryDequeue ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef items As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> TryDequeue(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>^% items
)
```

**F#**<br />
``` F#
member TryDequeue : 
        items : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T> byref -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function TryDequeue(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Collections_DoubleBufferedQueue_1">*T*</a>)<br />The items that were dequeued.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of items left in the queue after dequeuing as many items as possible.

## See Also


#### Reference
<a href="T_GSF_Collections_DoubleBufferedQueue_1">DoubleBufferedQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />