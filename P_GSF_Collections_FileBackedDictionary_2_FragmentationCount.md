# FileBackedDictionary(*TKey*, *TValue*).FragmentationCount Property 
 

Gets the number of operations that fragment the lookup table that have occurred since the last time the lookup table was compacted.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FragmentationCount { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FragmentationCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FragmentationCount {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
member FragmentationCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_FragmentationCount();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
This value is not stored in the file and may therefore be inaccurate if the lookup table has not been compacted since the last time it was opened.

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />