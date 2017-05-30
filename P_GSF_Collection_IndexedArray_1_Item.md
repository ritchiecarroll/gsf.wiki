# IndexedArray(*T*).Item Property 
 

Gets/Sets the items in this array. Returns the default(t) if the item does not exist, or default(t) is the item in the list.

**Namespace:**&nbsp;<a href="N_GSF_Collection">GSF.Collection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T this[
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
	Get
	Set
```

**C++**<br />
``` C++
public:
property T default[<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index] {
	T get (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index);
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, T value);
}
```

**F#**<br />
``` F#
member Item : 'T with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Item(index);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the index position to lookup</dd></dl>

#### Property Value
Type: <a href="T_GSF_Collection_IndexedArray_1">*T*</a>

## See Also


#### Reference
<a href="T_GSF_Collection_IndexedArray_1">IndexedArray(T) Class</a><br /><a href="N_GSF_Collection">GSF.Collection Namespace</a><br />