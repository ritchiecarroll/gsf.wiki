# DoubleBufferedQueue(*T*).TryEnqueue Method 
 

Attempts to enqueue a collection of items into the double-buffered queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryEnqueue(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> items
)
```

**VB**<br />
``` VB
Public Function TryEnqueue ( 
	items As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryEnqueue(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ items
)
```

**F#**<br />
``` F#
member TryEnqueue : 
        items : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryEnqueue(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_DoubleBufferedQueue_1">*T*</a>)<br />The collection of items to be enqueued.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the items were successfully enqueued; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Collections_DoubleBufferedQueue_1">DoubleBufferedQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />