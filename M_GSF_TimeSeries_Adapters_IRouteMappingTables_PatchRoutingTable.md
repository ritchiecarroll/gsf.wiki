# IRouteMappingTables.PatchRoutingTable Method 
 

Patches the existing routing table with the supplied adapters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void PatchRoutingTable(
	<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a> producerAdapters,
	<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a> consumerAdapters
)
```

**VB**<br />
``` VB
Sub PatchRoutingTable ( 
	producerAdapters As <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a>,
	consumerAdapters As <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a>
)
```

**C++**<br />
``` C++
void PatchRoutingTable(
	<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a>^ producerAdapters, 
	<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a>^ consumerAdapters
)
```

**F#**<br />
``` F#
abstract PatchRoutingTable : 
        producerAdapters : <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a> * 
        consumerAdapters : <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function PatchRoutingTable(producerAdapters, consumerAdapters);
```


#### Parameters
&nbsp;<dl><dt>producerAdapters</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">GSF.TimeSeries.Adapters.RoutingTablesAdaptersList</a><br />all of the producers</dd><dt>consumerAdapters</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">GSF.TimeSeries.Adapters.RoutingTablesAdaptersList</a><br />all of the consumers</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">IRouteMappingTables Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />