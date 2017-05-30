# ActionAdapterCollection.DisposeItem Method 
 

Unwires events and disposes of <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> implementation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void DisposeItem(
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> item
)
```

**VB**<br />
``` VB
Protected Overrides Sub DisposeItem ( 
	item As <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>
)
```

**C++**<br />
``` C++
protected:
virtual void DisposeItem(
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>^ item
) override
```

**F#**<br />
``` F#
abstract DisposeItem : 
        item : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> -> unit 
override DisposeItem : 
        item : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function DisposeItem(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">GSF.TimeSeries.Adapters.IActionAdapter</a><br /><a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> to dispose.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />