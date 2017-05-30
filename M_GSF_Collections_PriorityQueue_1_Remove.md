# PriorityQueue(*T*).Remove Method 
 

Removes the first occurrence of a specific object from the <a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	T item
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	T item
) sealed
```

**F#**<br />
``` F#
abstract Remove : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Remove : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Remove(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_PriorityQueue_1">*T*</a><br />The object to remove from the <a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T)</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if *item* was successfully removed from the <a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T)</a>; otherwise, false. This method also returns false if *item* is not found in the original <a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T)</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bye7h94w" target="_blank">ICollection(T).Remove(T)</a><br />

## Remarks
After removing an item from the queue, the heap will need to be fixed, therefore this is an O(log n) operation.

## See Also


#### Reference
<a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />