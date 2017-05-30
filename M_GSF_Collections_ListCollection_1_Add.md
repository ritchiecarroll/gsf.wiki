# ListCollection(*T*).Add Method 
 

Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Add(
	T item
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	item As T
)
```

**C++**<br />
``` C++
public:
virtual void Add(
	T item
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        item : 'T -> unit 
override Add : 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function Add(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ListCollection_1">*T*</a><br />The object to add to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ListCollection_1">ListCollection(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />