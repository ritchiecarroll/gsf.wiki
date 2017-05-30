# ProcessDictionary(*TKey*, *TValue*).AddOrUpdate Method (*TKey*, Func(*TKey*, *TValue*), Func(*TKey*, *TValue*, *TValue*))
 

Adds a key/value pair to the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key already exists.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TValue AddOrUpdate(
	TKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue> addValueFactory,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TKey, TValue, TValue> updateValueFactory
)
```

**VB**<br />
``` VB
Public Function AddOrUpdate ( 
	key As TKey,
	addValueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TKey, TValue),
	updateValueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(Of TKey, TValue, TValue)
) As TValue
```

**C++**<br />
``` C++
public:
TValue AddOrUpdate(
	TKey key, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue>^ addValueFactory, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TKey, TValue, TValue>^ updateValueFactory
)
```

**F#**<br />
``` F#
member AddOrUpdate : 
        key : 'TKey * 
        addValueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TKey, 'TValue> * 
        updateValueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><'TKey, 'TValue, 'TValue> -> 'TValue 

```

**JavaScript**<br />
``` JavaScript
function AddOrUpdate(key, addValueFactory, updateValueFactory);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />The key to be added or whose value should be updated</dd><dt>addValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>)<br />The function used to generate a value for an absent key</dd><dt>updateValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>)<br />The function used to generate a new value for an existing key based on the key's existing value</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The new value for the key. This will be either be the result of addValueFactory (if the key was absent) or the result of updateValueFactory (if the key was present).

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />