# PriorityQueue(*T*).Enqueue Method 
 

Enqueues an item into the queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Enqueue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority,
	T item
)
```

**VB**<br />
``` VB
Public Sub Enqueue ( 
	priority As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As T
)
```

**C++**<br />
``` C++
public:
void Enqueue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority, 
	T item
)
```

**F#**<br />
``` F#
member Enqueue : 
        priority : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 

```

**JavaScript**<br />
``` JavaScript
function Enqueue(priority, item);
```


#### Parameters
&nbsp;<dl><dt>priority</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The priority of the item.</dd><dt>item</dt><dd>Type: <a href="T_GSF_Collections_PriorityQueue_1">*T*</a><br />The item to be enqueued.</dd></dl>

## Remarks
After adding an item to the queue, the heap will need to be fixed, therefore this is an O(log n) operation.

## See Also


#### Reference
<a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />