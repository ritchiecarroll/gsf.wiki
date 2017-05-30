# ProcessQueue(*T*).ProcessItemFunctionSignature Delegate
 

Function signature that defines a method to process items one at a time.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void ProcessItemFunctionSignature(
	T item
)
```

**VB**<br />
``` VB
Public Delegate Sub ProcessItemFunctionSignature ( 
	item As T
)
```

**C++**<br />
``` C++
public delegate void ProcessItemFunctionSignature(
	T item
)
```

**F#**<br />
``` F#
type ProcessItemFunctionSignature = 
    delegate of 
        item : 'T -> unit
```

**JavaScript**<br />
``` JavaScript
function(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />Item to be processed.</dd></dl>

## Remarks

Required unless <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> is implemented.

Creates an asynchronous <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to process individual items - one item at a time - on multiple threads.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />