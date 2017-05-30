# ListCollection(*T*).CopyTo Method 
 

Copies the elements of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	T[] array,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As T(),
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<T>^ array, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : 'T[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override CopyTo : 
        array : 'T[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function CopyTo(array, index);
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_GSF_Collections_ListCollection_1">*T*</a>[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that is the destination of the elements copied from <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>. The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> must have zero-based indexing.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in *array* at which copying begins.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than 0.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The number of elements in the source <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> is greater than the available space from *index* to the end of the destination *array*.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ListCollection_1">ListCollection(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />