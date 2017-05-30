# PriorityQueue(*T*).GetEnumerator Method 
 

Returns an enumerator that iterates through the collection.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a><T> GetEnumerator()
```

**VB**<br />
``` VB
Public Function GetEnumerator As <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a>(Of T)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a><T>^ GetEnumerator() sealed
```

**F#**<br />
``` F#
abstract GetEnumerator : unit -> <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a><'T> 
override GetEnumerator : unit -> <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a><'T> 
```

**JavaScript**<br />
``` JavaScript
function GetEnumerator();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a>(<a href="T_GSF_Collections_PriorityQueue_1">*T*</a>)<br />A <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator(T)</a> that can be used to iterate through the collection.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">IEnumerable(T).GetEnumerator()</a><br />

## Remarks
The enumerator performs an in-order traversal of the heap, so the caller should expect that items will be iterated in no particular order. Any operations that would modify the collection during iteration will cause the enumerator to throw an <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />