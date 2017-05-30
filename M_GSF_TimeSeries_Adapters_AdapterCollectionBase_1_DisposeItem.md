# AdapterCollectionBase(*T*).DisposeItem Method 
 

Un-wires events and disposes of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void DisposeItem(
	T item
)
```

**VB**<br />
``` VB
Protected Overridable Sub DisposeItem ( 
	item As T
)
```

**C++**<br />
``` C++
protected:
virtual void DisposeItem(
	T item
)
```

**F#**<br />
``` F#
abstract DisposeItem : 
        item : 'T -> unit 
override DisposeItem : 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function DisposeItem(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">*T*</a><br /><a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> to dispose.</dd></dl>

## Remarks
Derived classes should override if more events are defined.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />