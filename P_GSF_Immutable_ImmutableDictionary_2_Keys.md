# ImmutableDictionary(*TKey*, *TValue*).Keys Property 
 

Gets an <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> containing the keys of the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TKey> Keys { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Keys As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of TKey)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TKey>^ Keys {
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TKey>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Keys : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><'TKey> with get
override Keys : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><'TKey> with get
```

**JavaScript**<br />
``` JavaScript
function get_Keys();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_Immutable_ImmutableDictionary_2">*TKey*</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> containing the keys of the object that implements <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/1ebzfbyx" target="_blank">IDictionary(TKey, TValue).Keys</a><br />

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableDictionary_2">ImmutableDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />