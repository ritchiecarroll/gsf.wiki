# SortedQueue(*TKey*, *TValue*).TryGetValue Method 
 

Attempts to get the provided item.

**Namespace:**&nbsp;<a href="N_GSF_Collection">GSF.Collection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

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
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetValue(
	TKey key, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] TValue% value
)
```

**F#**<br />
``` F#
member TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetValue(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collection_SortedQueue_2">*TKey*</a><br /></dd><dt>value</dt><dd>Type: <a href="T_GSF_Collection_SortedQueue_2">*TValue*</a><br /></dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Collection.SortedQueue`2.TryGetValue(`0,`1@)"\]

## See Also


#### Reference
<a href="T_GSF_Collection_SortedQueue_2">SortedQueue(TKey, TValue) Class</a><br /><a href="N_GSF_Collection">GSF.Collection Namespace</a><br />