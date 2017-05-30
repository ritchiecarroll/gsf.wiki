# IRouteMappingTables Interface
 

An interface to provide a custom implementation of the routing functionality of the <a href="T_GSF_TimeSeries_Adapters_RoutingTables">RoutingTables</a>

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IRouteMappingTables
```

**VB**<br />
``` VB
Public Interface IRouteMappingTables
```

**C++**<br />
``` C++
public interface class IRouteMappingTables
```

**F#**<br />
``` F#
type IRouteMappingTables =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.IRouteMappingTables = function();
GSF.TimeSeries.Adapters.IRouteMappingTables.createInterface('GSF.TimeSeries.Adapters.IRouteMappingTables');
```

The IRouteMappingTables type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IRouteMappingTables_RouteCount">RouteCount</a></td><td>
Gets the number of routes in this routing table.</td></tr></table>&nbsp;
<a href="#iroutemappingtables-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IRouteMappingTables_Initialize">Initialize</a></td><td>
Assigns the status messaging callbacks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IRouteMappingTables_InjectMeasurements">InjectMeasurements</a></td><td>
This method will directly inject measurements into the routing table and use a shared local input adapter. For contention reasons, it is not recommended this be its default use case, but it is necessary at times.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IRouteMappingTables_PatchRoutingTable">PatchRoutingTable</a></td><td>
Patches the existing routing table with the supplied adapters.</td></tr></table>&nbsp;
<a href="#iroutemappingtables-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />