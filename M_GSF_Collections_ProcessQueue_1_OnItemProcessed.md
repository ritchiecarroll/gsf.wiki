# ProcessQueue(*T*).OnItemProcessed Method 
 

Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemProcessed">ItemProcessed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnItemProcessed(
	T item
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnItemProcessed ( 
	item As T
)
```

**C++**<br />
``` C++
protected:
virtual void OnItemProcessed(
	T item
)
```

**F#**<br />
``` F#
abstract OnItemProcessed : 
        item : 'T -> unit 
override OnItemProcessed : 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnItemProcessed(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />A generic type T to be passed to ItemProcessed.</dd></dl>

## Remarks
Derived classes cannot raise events of their base classes, so we expose event wrapper methods to accommodate as needed.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />