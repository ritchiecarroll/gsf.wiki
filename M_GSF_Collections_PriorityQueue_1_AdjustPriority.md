# PriorityQueue(*T*).AdjustPriority Method 
 

Adds the given value to the priority of all values in the priority queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AdjustPriority(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delta
)
```

**VB**<br />
``` VB
Public Sub AdjustPriority ( 
	delta As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void AdjustPriority(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delta
)
```

**F#**<br />
``` F#
member AdjustPriority : 
        delta : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AdjustPriority(delta);
```


#### Parameters
&nbsp;<dl><dt>delta</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The amount by which to adjust priorities.</dd></dl>

## Remarks
This allows for adjusting the priorities of all items in the heap without having to fix the heap each time a priority is changed. This can be useful to increase the priorities of items that have been in the queue for significant periods of time to prevent starvation. This is an O(n) operation.

## See Also


#### Reference
<a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />