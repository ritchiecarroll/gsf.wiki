# DictionaryList(*TKey*, *TValue*).CopyTo Method 
 

Copies the elements of the <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>[] array,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> arrayIndex
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)(),
	arrayIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>^ array, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> arrayIndex
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>[] * 
        arrayIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override CopyTo : 
        array : <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>[] * 
        arrayIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function CopyTo(array, arrayIndex);
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">System.Collections.Generic.KeyValuePair</a>(<a href="T_GSF_Collections_DictionaryList_2">*TKey*</a>, <a href="T_GSF_Collections_DictionaryList_2">*TValue*</a>)[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that is the destination of the elements copied from <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a>. The array must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## See Also


#### Reference
<a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />