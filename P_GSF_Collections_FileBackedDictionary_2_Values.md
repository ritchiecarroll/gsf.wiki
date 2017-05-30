# FileBackedDictionary(*TKey*, *TValue*).Values Property 
 

Gets an <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a> containing the values in the <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TValue> Values { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Values As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of TValue)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TValue>^ Values {
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><TValue>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Values : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><'TValue> with get
override Values : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><'TValue> with get
```

**JavaScript**<br />
``` JavaScript
function get_Values();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_Collections_FileBackedDictionary_2">*TValue*</a>)<br />An <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a> containing the values in the object that implements <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0yxt5h4s" target="_blank">IDictionary(TKey, TValue).Values</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />