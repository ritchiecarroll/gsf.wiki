# ProcessDictionary(*TKey*, *TValue*).Item Property (*TKey*)
 

Gets or sets the value associated with the specified key.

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
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />The key of the value to get or set.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value associated with the specified key. If the specified key is not found, a get operation throws a KeyNotFoundException, and a set operation creates a new element with the specified key.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/zyxt2e2h" target="_blank">IDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>key is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9a35cy81" target="_blank">KeyNotFoundException</a></td><td>The property is retrieved and key does not exist in the collection.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_Item">Item Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />