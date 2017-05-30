# ProcessQueue(*T*).ProcessItemsFunctionSignature Delegate
 

Function signature that defines a method to process multiple items at once.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void ProcessItemsFunctionSignature(
	T[] items
)
```

**VB**<br />
``` VB
Public Delegate Sub ProcessItemsFunctionSignature ( 
	items As T()
)
```

**C++**<br />
``` C++
public delegate void ProcessItemsFunctionSignature(
	array<T>^ items
)
```

**F#**<br />
``` F#
type ProcessItemsFunctionSignature = 
    delegate of 
        items : 'T[] -> unit
```

**JavaScript**<br />
``` JavaScript
function(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]<br />Items to be processed.</dd></dl>

## Remarks

Required unless <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemFunction">ProcessItemFunction</a> is implemented.

Creates an asynchronous <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to process groups of items simultaneously on multiple threads.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />