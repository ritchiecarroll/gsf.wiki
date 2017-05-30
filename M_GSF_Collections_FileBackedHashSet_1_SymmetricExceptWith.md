# FileBackedHashSet(*T*).SymmetricExceptWith Method 
 

Modifies the current set so that it contains only elements that are present either in the current set or in the specified collection, but not both.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SymmetricExceptWith(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> other
)
```

**VB**<br />
``` VB
Public Sub SymmetricExceptWith ( 
	other As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void SymmetricExceptWith(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ other
) sealed
```

**F#**<br />
``` F#
abstract SymmetricExceptWith : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
override SymmetricExceptWith : 
        other : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SymmetricExceptWith(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_FileBackedHashSet_1">*T*</a>)<br />The collection to compare to the current set.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd411718" target="_blank">ISet(T).SymmetricExceptWith(IEnumerable(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*other* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />