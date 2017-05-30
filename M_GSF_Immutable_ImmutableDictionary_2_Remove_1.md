# ImmutableDictionary(*TKey*, *TValue*).Remove Method (*TKey*)
 

Removes the element with the specified key from the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	TKey key
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	key As TKey
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	TKey key
) sealed
```

**F#**<br />
``` F#
abstract Remove : 
        key : 'TKey -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Remove : 
        key : 'TKey -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Remove(key);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Immutable_ImmutableDictionary_2">*TKey*</a><br />The key of the element to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the element is successfully removed; otherwise, false. This method also returns false if *key* was not found in the original <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k8s489f0" target="_blank">IDictionary(TKey, TValue).Remove(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableDictionary_2">ImmutableDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Immutable_ImmutableDictionary_2_Remove">Remove Overload</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />