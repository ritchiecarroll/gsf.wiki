# AdapterCollectionBase(*T*).InitializeItem Method 
 

Wires events and initializes new <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void InitializeItem(
	T item
)
```

**VB**<br />
``` VB
Protected Overridable Sub InitializeItem ( 
	item As T
)
```

**C++**<br />
``` C++
protected:
virtual void InitializeItem(
	T item
)
```

**F#**<br />
``` F#
abstract InitializeItem : 
        item : 'T -> unit 
override InitializeItem : 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function InitializeItem(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">*T*</a><br />New <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementation.</dd></dl>

## Remarks
Derived classes should override if more events are defined.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />