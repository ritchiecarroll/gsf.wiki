# DictionaryList(*TKey*, *TValue*).Item Property (Int32)
 

Gets or sets the element at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue> this[
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue> default[<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index] {
	<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue> get (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index) sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue> value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue> with get, set
override Item : <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Item(index);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to get or set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(<a href="T_GSF_Collections_DictionaryList_2">*TKey*</a>, <a href="T_GSF_Collections_DictionaryList_2">*TValue*</a>)<br />The element at the specified index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_DictionaryList_2_Item">Item Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />