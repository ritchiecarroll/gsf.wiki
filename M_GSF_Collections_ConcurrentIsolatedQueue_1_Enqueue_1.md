# ConcurrentIsolatedQueue(*T*).Enqueue Method (*T*[], Int32, Int32)
 

Adds the provided items to the <a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Enqueue(
	T[] items,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub Enqueue ( 
	items As T(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void Enqueue(
	array<T>^ items, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
member Enqueue : 
        items : 'T[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Enqueue(items, offset, length);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">*T*</a>[]<br />the items to add</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the offset position</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the length</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ConcurrentIsolatedQueue_1_Enqueue">Enqueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />