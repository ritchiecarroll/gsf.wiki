# ProcessQueue(*T*).IndexOf Method (*T*)
 

Searches for the specified object and returns the zero-based index of the first occurrence within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOf(
	T item
)
```

**VB**<br />
``` VB
Public Overridable Function IndexOf ( 
	item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOf(
	T item
)
```

**F#**<br />
``` F#
abstract IndexOf : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override IndexOf : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function IndexOf(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The object to locate in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>. The value can be null for reference types.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the first occurrence of item within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, if found; otherwise, –1.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3w0148af" target="_blank">IList(T).IndexOf(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_IndexOf">IndexOf Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />