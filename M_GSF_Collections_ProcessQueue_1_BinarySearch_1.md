# ProcessQueue(*T*).BinarySearch Method (*T*)
 

Searches the entire sorted <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, using a binary search algorithm, for an element using the default comparer and returns the zero-based index of the element.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinarySearch(
	T item
)
```

**VB**<br />
``` VB
Public Overridable Function BinarySearch ( 
	item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinarySearch(
	T item
)
```

**F#**<br />
``` F#
abstract BinarySearch : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override BinarySearch : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function BinarySearch(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The object to locate. The value can be null for reference types.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of item in the sorted <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, if item is found; otherwise, a negative number that is the bitwise complement of the index of the next element that is larger than item or, if there is no larger element, the bitwise complement of count.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The default comparer, Generic.Comparer.Default, cannot find an implementation of the IComparable generic interface or the IComparable interface for type T.</td></tr></table>

## Remarks
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> must be sorted in order for this function to return an accurate result.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_BinarySearch">BinarySearch Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />