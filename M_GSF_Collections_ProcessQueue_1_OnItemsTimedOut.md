# ProcessQueue(*T*).OnItemsTimedOut Method 
 

Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemsTimedOut">ItemsTimedOut</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnItemsTimedOut(
	T[] items
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnItemsTimedOut ( 
	items As T()
)
```

**C++**<br />
``` C++
protected:
virtual void OnItemsTimedOut(
	array<T>^ items
)
```

**F#**<br />
``` F#
abstract OnItemsTimedOut : 
        items : 'T[] -> unit 
override OnItemsTimedOut : 
        items : 'T[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnItemsTimedOut(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]<br />An array of generic type T to be passed to ItemsProcessed.</dd></dl>

## Remarks
Derived classes cannot raise events of their base classes, so we expose event wrapper methods to accommodate as needed.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />