# ProcessDictionary(*TKey*, *TValue*).GetOrAdd Method (*TKey*, Func(*TKey*, *TValue*))
 

Adds a key/value pair to the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> if the key does not already exist.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TValue GetOrAdd(
	TKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue> valueFactory
)
```

**VB**<br />
``` VB
Public Function GetOrAdd ( 
	key As TKey,
	valueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TKey, TValue)
) As TValue
```

**C++**<br />
``` C++
public:
TValue GetOrAdd(
	TKey key, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue>^ valueFactory
)
```

**F#**<br />
``` F#
member GetOrAdd : 
        key : 'TKey * 
        valueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TKey, 'TValue> -> 'TValue 

```

**JavaScript**<br />
``` JavaScript
function GetOrAdd(key, valueFactory);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />The key to be added to the dictionary if it does not already exist.</dd><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>)<br />The function used to generate a value for the key.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value of the key in the dictionary.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_GetOrAdd">GetOrAdd Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />