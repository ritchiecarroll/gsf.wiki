# FileBackedDictionary(*TKey*, *TValue*).Add Method (*TKey*, *TValue*)
 

Adds an element with the provided key and value to the <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Add(
	TKey key,
	TValue value
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	key As TKey,
	value As TValue
)
```

**C++**<br />
``` C++
public:
virtual void Add(
	TKey key, 
	TValue value
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        key : 'TKey * 
        value : 'TValue -> unit 
override Add : 
        key : 'TKey * 
        value : 'TValue -> unit 
```

**JavaScript**<br />
``` JavaScript
function Add(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_FileBackedDictionary_2">*TKey*</a><br />The object to use as the key of the element to add.</dd><dt>value</dt><dd>Type: <a href="T_GSF_Collections_FileBackedDictionary_2">*TValue*</a><br />The object to use as the value of the element to add.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/cy7xta5e" target="_blank">IDictionary(TKey, TValue).Add(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>An element with the same key already exists in the <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_FileBackedDictionary_2_Add">Add Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />