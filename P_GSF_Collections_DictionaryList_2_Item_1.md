# DictionaryList(*TKey*, *TValue*).Item Property (*TKey*)
 

Gets or sets the element with the specified key.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TValue this[
	TKey key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As TKey
) As TValue
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property TValue default[TKey key] {
	TValue get (TKey key) sealed;
	void set (TKey key, TValue value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : 'TValue with get, set
override Item : 'TValue with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Item(key);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_DictionaryList_2">*TKey*</a><br />The key of the element to get or set.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_DictionaryList_2">*TValue*</a><br />The element with the specified key.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/zyxt2e2h" target="_blank">IDictionary(TKey, TValue).Item(TKey)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_DictionaryList_2_Item">Item Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />