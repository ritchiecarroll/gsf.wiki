# ImmutableDictionary(*TKey*, *TValue*).ContainsKey Method 
 

Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> contains an element with the specified key.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ContainsKey(
	TKey key
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	key As TKey
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ContainsKey(
	TKey key
) sealed
```

**F#**<br />
``` F#
abstract ContainsKey : 
        key : 'TKey -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override ContainsKey : 
        key : 'TKey -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function ContainsKey(key);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Immutable_ImmutableDictionary_2">*TKey*</a><br />The key to locate in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> contains an element with the key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/htszx2dy" target="_blank">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableDictionary_2">ImmutableDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />