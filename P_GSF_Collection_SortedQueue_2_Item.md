# SortedQueue(*TKey*, *TValue*).Item Property 
 

An indexer

**Namespace:**&nbsp;<a href="N_GSF_Collection">GSF.Collection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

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
property TValue default[TKey key] {
	TValue get (TKey key);
	void set (TKey key, TValue value);
}
```

**F#**<br />
``` F#
member Item : 'TValue with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Item(key);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collection_SortedQueue_2">*TKey*</a><br /></dd></dl>

#### Return Value
Type: <a href="T_GSF_Collection_SortedQueue_2">*TValue*</a><br />

## See Also


#### Reference
<a href="T_GSF_Collection_SortedQueue_2">SortedQueue(TKey, TValue) Class</a><br /><a href="N_GSF_Collection">GSF.Collection Namespace</a><br />