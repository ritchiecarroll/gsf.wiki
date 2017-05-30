# ProcessQueue(*T*).OnItemsProcessed Method 
 

Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemsProcessed">ItemsProcessed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnItemsProcessed(
	T[] items
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnItemsProcessed ( 
	items As T()
)
```

**C++**<br />
``` C++
protected:
virtual void OnItemsProcessed(
	array<T>^ items
)
```

**F#**<br />
``` F#
abstract OnItemsProcessed : 
        items : 'T[] -> unit 
override OnItemsProcessed : 
        items : 'T[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnItemsProcessed(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]<br />An array of generic type T to be passed to ItemsProcessed.</dd></dl>

## Remarks
Derived classes cannot raise events of their base classes, so we expose event wrapper methods to accommodate as needed.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />