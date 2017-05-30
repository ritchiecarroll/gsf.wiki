# FileBackedDictionary(*TKey*, *TValue*) Constructor (IEqualityComparer(*TKey*))
 

Creates a new instance of the <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FileBackedDictionary(
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey> keyComparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	keyComparer As <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(Of TKey)
)
```

**C++**<br />
``` C++
public:
FileBackedDictionary(
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey>^ keyComparer
)
```

**F#**<br />
``` F#
new : 
        keyComparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><'TKey> -> FileBackedDictionary
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.FileBackedDictionary = function(keyComparer);
```


#### Parameters
&nbsp;<dl><dt>keyComparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="T_GSF_Collections_FileBackedDictionary_2">*TKey*</a>)<br />The equality comparer used to compare keys in the dictionary.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Either *TKey* or *TValue* cannot be serialized.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_FileBackedDictionary_2__ctor">FileBackedDictionary(TKey, TValue) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />