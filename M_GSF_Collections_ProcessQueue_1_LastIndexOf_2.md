# ProcessQueue(*T*).LastIndexOf Method (*T*, Int32, Int32)
 

Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that contains the specified number of elements and ends at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> LastIndexOf(
	T item,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Overridable Function LastIndexOf ( 
	item As T,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> LastIndexOf(
	T item, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
abstract LastIndexOf : 
        item : 'T * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override LastIndexOf : 
        item : 'T * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function LastIndexOf(item, index, count);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The object to locate in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>. The value can be null for reference types.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the backward search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to search.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the last occurrence of item within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that contains count number of elements and ends at index, if found; otherwise, –1.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>index is outside the range of valid indexes for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> -or- count is less than 0 -or- index and count do not specify a valid section in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_LastIndexOf">LastIndexOf Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />