# ProcessDictionary(*TKey*, *TValue*).IndexOfValue Method 
 

Searches for the specified value and returns the zero-based index of the first occurrence within the entire <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOfValue(
	TValue value
)
```

**VB**<br />
``` VB
Public Function IndexOfValue ( 
	value As TValue
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOfValue(
	TValue value
)
```

**F#**<br />
``` F#
member IndexOfValue : 
        value : 'TValue -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function IndexOfValue(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />The value to locate in the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a>. The value can be null for reference types.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the first occurrence of value within the entire <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a>, if found; otherwise, -1.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />