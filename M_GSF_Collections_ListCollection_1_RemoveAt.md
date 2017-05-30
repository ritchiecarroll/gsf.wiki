# ListCollection(*T*).RemoveAt Method 
 

Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void RemoveAt(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Sub RemoveAt ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void RemoveAt(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
) sealed
```

**F#**<br />
``` F#
abstract RemoveAt : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override RemoveAt : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function RemoveAt(index);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to remove.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/c93ab5c9" target="_blank">IList(T).RemoveAt(Int32)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/x5zwtyhy" target="_blank">IList.RemoveAt(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than zero.-or-*index* is equal to or greater than <a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ListCollection_1">ListCollection(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />