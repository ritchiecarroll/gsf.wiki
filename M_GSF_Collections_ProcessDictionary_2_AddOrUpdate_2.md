# ProcessDictionary(*TKey*, *TValue*).AddOrUpdate Method (*TKey*, *TValue*)
 

Adds a key/value pair to the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key already exists.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TValue AddOrUpdate(
	TKey key,
	TValue value
)
```

**VB**<br />
``` VB
Public Function AddOrUpdate ( 
	key As TKey,
	value As TValue
) As TValue
```

**C++**<br />
``` C++
public:
TValue AddOrUpdate(
	TKey key, 
	TValue value
)
```

**F#**<br />
``` F#
member AddOrUpdate : 
        key : 'TKey * 
        value : 'TValue -> 'TValue 

```

**JavaScript**<br />
``` JavaScript
function AddOrUpdate(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />The key to be added or updated.</dd><dt>value</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value to be assigned to the key.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value of the key in the dictionary after updating.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />