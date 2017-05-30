# FileBackedHashSet(*T*).Add Method 
 

Adds an element to the current set and returns a value to indicate if the element was successfully added.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Add(
	T item
)
```

**VB**<br />
``` VB
Public Function Add ( 
	item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Add(
	T item
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Add : 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Add(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_FileBackedHashSet_1">*T*</a><br />The element to add to the set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the element is added to the set; false if the element is already in the set.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd412075" target="_blank">ISet(T).Add(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />