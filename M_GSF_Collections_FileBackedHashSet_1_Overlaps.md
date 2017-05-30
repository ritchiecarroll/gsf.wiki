# FileBackedHashSet(*T*).Overlaps Method 
 

Determines whether the current set overlaps with the specified collection.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Overlaps(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> other
)
```

**VB**<br />
``` VB
Public Function Overlaps ( 
	other As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Overlaps(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ other
) sealed
```

**F#**<br />
``` F#
abstract Overlaps : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Overlaps : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Overlaps(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_FileBackedHashSet_1">*T*</a>)<br />The collection to compare to the current set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the current set and *other* share at least one common element; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd412095" target="_blank">ISet(T).Overlaps(IEnumerable(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*other* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />