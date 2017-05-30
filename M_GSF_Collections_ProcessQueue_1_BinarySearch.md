# ProcessQueue(*T*).BinarySearch Method (Int32, Int32, *T*, IComparer(*T*))
 

Searches a range of elements in the sorted <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, using a binary search algorithm, for an element using the specified comparer and returns the zero-based index of the element.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinarySearch(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count,
	T item,
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T> comparer
)
```

**VB**<br />
``` VB
Public Overridable Function BinarySearch ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As T,
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinarySearch(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count, 
	T item, 
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T>^ comparer
)
```

**F#**<br />
``` F#
abstract BinarySearch : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override BinarySearch : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function BinarySearch(index, count, item, comparer);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the range to search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the range to search.</dd><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The object to locate. The value can be null for reference types.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Generic.IComparer implementation to use when comparing elements -or- null to use the default comparer: Generic.Comparer(Of T).Default</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of item in the sorted <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, if item is found; otherwise, a negative number that is the bitwise complement of the index of the next element that is larger than item or, if there is no larger element, the bitwise complement of count.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>startIndex is outside the range of valid indexes for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> -or- count is less than 0 -or- startIndex and count do not specify a valid section in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a></td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The default comparer, Generic.Comparer.Default, cannot find an implementation of the IComparable generic interface or the IComparable interface for type T.</td></tr></table>

## Remarks
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> must be sorted in order for this function to return an accurate result.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_BinarySearch">BinarySearch Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />