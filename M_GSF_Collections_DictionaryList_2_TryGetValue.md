# DictionaryList(*TKey*, *TValue*).TryGetValue Method 
 

Gets the value associated with the specified key.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetValue(
	TKey key,
	out TValue value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As TKey,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef value As TValue
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetValue(
	TKey key, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] TValue% value
) sealed
```

**F#**<br />
``` F#
abstract TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TryGetValue(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_DictionaryList_2">*TKey*</a><br />The key whose value to get.</dd><dt>value</dt><dd>Type: <a href="T_GSF_Collections_DictionaryList_2">*TValue*</a><br />When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the value parameter. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> contains an element with the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bb299639" target="_blank">IDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />