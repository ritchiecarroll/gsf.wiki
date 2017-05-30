# ConcurrentIsolatedQueue(*T*).Dequeue Method 
 

Dequeues all of the items into the provided array

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Dequeue(
	T[] items,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startingIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Function Dequeue ( 
	items As T(),
	startingIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Dequeue(
	array<T>^ items, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startingIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
member Dequeue : 
        items : 'T[] * 
        startingIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function Dequeue(items, startingIndex, length);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">*T*</a>[]<br />where to put the items</dd><dt>startingIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the starting index</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the maximum number of times to store</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />the number of items dequeued

## See Also


#### Reference
<a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />