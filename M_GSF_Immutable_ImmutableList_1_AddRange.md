# ImmutableList(*T*).AddRange Method 
 

Adds the elements of the specified collection to the end of the <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddRange(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> collection
)
```

**VB**<br />
``` VB
Public Sub AddRange ( 
	collection As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
void AddRange(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ collection
)
```

**F#**<br />
``` F#
member AddRange : 
        collection : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddRange(collection);
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Immutable_ImmutableList_1">*T*</a>)<br />The collection whose elements should be added to the end of the <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a>. The collection itself cannot be null, but it can contain elements that are null</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T) Class</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />