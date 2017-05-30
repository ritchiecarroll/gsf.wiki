# FileBackedHashSet(*T*).IntersectWith Method 
 

Modifies the current set so that it contains only elements that are also in a specified collection.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void IntersectWith(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> other
)
```

**VB**<br />
``` VB
Public Sub IntersectWith ( 
	other As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void IntersectWith(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ other
) sealed
```

**F#**<br />
``` F#
abstract IntersectWith : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
override IntersectWith : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function IntersectWith(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_FileBackedHashSet_1">*T*</a>)<br />The collection to compare to the current set.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd394889" target="_blank">ISet(T).IntersectWith(IEnumerable(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*other* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />