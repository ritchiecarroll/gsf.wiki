# PriorityQueue(*T*).Dequeue Method 
 

Gets the item with the highest priority and removes it from the queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T Dequeue()
```

**VB**<br />
``` VB
Public Function Dequeue As T
```

**C++**<br />
``` C++
public:
T Dequeue()
```

**F#**<br />
``` F#
member Dequeue : unit -> 'T 

```

**JavaScript**<br />
``` JavaScript
function Dequeue();
```


#### Return Value
Type: <a href="T_GSF_Collections_PriorityQueue_1">*T*</a><br />The item with the highest priority.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The queue is empty.</td></tr></table>

## Remarks
After removing an item from the queue, the heap will need to be fixed, therefore this is an O(log n) operation.

## See Also


#### Reference
<a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />