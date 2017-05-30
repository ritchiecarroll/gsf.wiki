# ProcessQueue(*T*).CanProcessItemFunctionSignature Delegate
 

Function signature that determines if an item can be currently processed.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanProcessItemFunctionSignature(
	T item
)
```

**VB**<br />
``` VB
Public Delegate Function CanProcessItemFunctionSignature ( 
	item As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public delegate <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanProcessItemFunctionSignature(
	T item
)
```

**F#**<br />
``` F#
type CanProcessItemFunctionSignature = 
    delegate of 
        item : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>
```

**JavaScript**<br />
``` JavaScript
function(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />Item to be checked for processing availability.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if item can be processed. The default is true.

## Remarks

Implementation of this function is optional. It is assumed that an item can be processed if this function is not defined

Items must eventually get to a state where they can be processed, or they will remain in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> indefinitely.

Note that when this function is implemented and ProcessingStyle = ManyAtOnce (i.e., <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> is defined), then each item presented for processing must evaluate as "CanProcessItem = True" before any items are processed.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />