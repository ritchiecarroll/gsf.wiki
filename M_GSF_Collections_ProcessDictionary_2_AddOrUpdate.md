# ProcessDictionary(*TKey*, *TValue*).AddOrUpdate Method (*TKey*, Func(*TKey*, *TValue*))
 

Adds a key/value pair to the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key already exists.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TValue AddOrUpdate(
	TKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue> valueFactory
)
```

**VB**<br />
``` VB
Public Function AddOrUpdate ( 
	key As TKey,
	valueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TKey, TValue)
) As TValue
```

**C++**<br />
``` C++
public:
TValue AddOrUpdate(
	TKey key, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue>^ valueFactory
)
```

**F#**<br />
``` F#
member AddOrUpdate : 
        key : 'TKey * 
        valueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TKey, 'TValue> -> 'TValue 

```

**JavaScript**<br />
``` JavaScript
function AddOrUpdate(key, valueFactory);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />The key to be added or updated.</dd><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>)<br />The function used to generate a value for the key.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value of the key in the dictionary after updating.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />