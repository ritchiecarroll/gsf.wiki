# ProcessQueue(*T*).Item Property 
 

Gets or sets the element at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual T this[
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
] { get; set; }
```

**VB**<br />
``` VB
Public Overridable Default Property Item ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property T default[<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index] {
	T get (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index);
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, T value);
}
```

**F#**<br />
``` F#
abstract Item : 'T with get, set
override Item : 'T with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Item(index);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to get or set.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The element at the specified index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>index is less than 0 -or- index is equal to or greater than <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> length.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />