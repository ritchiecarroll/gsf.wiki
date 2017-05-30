# OutputAdapterCollection.InitializeItem Method 
 

Wires events and initializes new <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> implementation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void InitializeItem(
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> item
)
```

**VB**<br />
``` VB
Protected Overrides Sub InitializeItem ( 
	item As <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>
)
```

**C++**<br />
``` C++
protected:
virtual void InitializeItem(
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>^ item
) override
```

**F#**<br />
``` F#
abstract InitializeItem : 
        item : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> -> unit 
override InitializeItem : 
        item : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function InitializeItem(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">GSF.TimeSeries.Adapters.IOutputAdapter</a><br />New <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> implementation.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />