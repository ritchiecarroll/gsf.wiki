# ProcessDictionary(*TKey*, *TValue*).CanProcessItemFunctionSignature Delegate
 

Function signature that determines if a key and value can be currently processed.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanProcessItemFunctionSignature(
	TKey key,
	TValue value
)
```

**VB**<br />
``` VB
Public Delegate Function CanProcessItemFunctionSignature ( 
	key As TKey,
	value As TValue
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public delegate <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanProcessItemFunctionSignature(
	TKey key, 
	TValue value
)
```

**F#**<br />
``` F#
type CanProcessItemFunctionSignature = 
    delegate of 
        key : 'TKey * 
        value : 'TValue -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>
```

**JavaScript**<br />
``` JavaScript
function(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a><br />key to be checked for processing availability.</dd><dt>value</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a><br />value to be checked for processing availability.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if key and value can be processed.

## Remarks

Implementation of this function is optional. It will be assumed that an item can be processed if this function is not defined

Items must eventually get to a state where they can be processed or they will remain in the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> indefinitely.

Note that when this function is implemented and <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> = ManyAtOnce (i.e., <a href="P_GSF_Collections_ProcessDictionary_2_ProcessItemsFunction">ProcessItemsFunction</a> is defined), then each item presented for processing must evaluate as "CanProcessItem = True" before any items are processed.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />