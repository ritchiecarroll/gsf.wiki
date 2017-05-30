# FileBackedDictionary(*TKey*, *TValue*) Constructor (String, IDictionary(*TKey*, *TValue*), IEqualityComparer(*TKey*))
 

Creates a new instance of the <a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FileBackedDictionary(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filePath,
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue> dictionary,
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey> keyComparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	filePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	dictionary As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of TKey, TValue),
	keyComparer As <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(Of TKey)
)
```

**C++**<br />
``` C++
public:
FileBackedDictionary(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filePath, 
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>^ dictionary, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey>^ keyComparer
)
```

**F#**<br />
``` F#
new : 
        filePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        dictionary : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><'TKey, 'TValue> * 
        keyComparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><'TKey> -> FileBackedDictionary
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.FileBackedDictionary = function(filePath, dictionary, keyComparer);
```


#### Parameters
&nbsp;<dl><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the file used to store the lookup table.</dd><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(<a href="T_GSF_Collections_FileBackedDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_FileBackedDictionary_2">*TValue*</a>)<br />The dictionary whose elements are copied to this dictionary.</dd><dt>keyComparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="T_GSF_Collections_FileBackedDictionary_2">*TKey*</a>)<br />The equality comparer used to compare keys in the dictionary.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*filePath* is a zero-length string, contains only white space, or contains one or more invalid characters as defined by <a href="http://msdn2.microsoft.com/en-us/library/ms143439" target="_blank">GetInvalidPathChars()</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*filePath* is null or *dictionary* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Either *TKey* or *TValue* cannot be serialized.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_FileBackedDictionary_2__ctor">FileBackedDictionary(TKey, TValue) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />