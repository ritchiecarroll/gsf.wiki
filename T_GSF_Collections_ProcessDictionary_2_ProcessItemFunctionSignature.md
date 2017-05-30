# ProcessDictionary(*TKey*, *TValue*).ProcessItemFunctionSignature Delegate
 

Function signature that defines a method to process a key and value one at a time.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void ProcessItemFunctionSignature(
	TKey key,
	TValue value
)
```

**VB**<br />
``` VB
Public Delegate Sub ProcessItemFunctionSignature ( 
	key As TKey,
	value As TValue
)
```

**C++**<br />
``` C++
public delegate void ProcessItemFunctionSignature(
	TKey key, 
	TValue value
)
```

**F#**<br />
``` F#
type ProcessItemFunctionSignature = 
    delegate of 
        key : 'TKey * 
        value : 'TValue -> unit
```

**JavaScript**<br />
``` JavaScript
function(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />key to be processed.</dd><dt>value</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />value to be processed.</dd></dl>

## Remarks

Required unless <a href="P_GSF_Collections_ProcessDictionary_2_ProcessItemsFunction">ProcessItemsFunction</a> is implemented.

Used when creating a <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> to process one item at a time.

Asynchronous <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> will process individual items on multiple threads


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />