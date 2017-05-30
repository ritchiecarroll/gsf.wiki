# RouteMappingHighLatencyLowCpu Class
 

Represents an alternative routing table that has intentional delays to lower overall CPU utilization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Adapters.RouteMappingHighLatencyLowCpu<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RouteMappingHighLatencyLowCpu : <a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">IRouteMappingTables</a>
```

**VB**<br />
``` VB
Public Class RouteMappingHighLatencyLowCpu
	Implements <a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">IRouteMappingTables</a>
```

**C++**<br />
``` C++
public ref class RouteMappingHighLatencyLowCpu : <a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">IRouteMappingTables</a>
```

**F#**<br />
``` F#
type RouteMappingHighLatencyLowCpu =  
    class
        interface <a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">IRouteMappingTables</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.RouteMappingHighLatencyLowCpu = function();

Type.createClass(
	'GSF.TimeSeries.Adapters.RouteMappingHighLatencyLowCpu',
	null,
	<a href="T_GSF_TimeSeries_Adapters_IRouteMappingTables">GSF.TimeSeries.Adapters.IRouteMappingTables</a>);
```

The RouteMappingHighLatencyLowCpu type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu__ctor">RouteMappingHighLatencyLowCpu</a></td><td>
Creates a RouteMappingHighLatencyLowCpu</td></tr></table>&nbsp;
<a href="#routemappinghighlatencylowcpu-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu_RouteCount">RouteCount</a></td><td>
Gets the number of routes in this routing table.</td></tr></table>&nbsp;
<a href="#routemappinghighlatencylowcpu-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu_Initialize">Initialize</a></td><td>
Assigns the status messaging callbacks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu_InjectMeasurements">InjectMeasurements</a></td><td>
This method will directly inject measurements into the routing table and use a shared local input adapter. For contention reasons, it is not recommended this be its default use case, but it is necessary at times.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu_PatchRoutingTable">PatchRoutingTable</a></td><td>
Patches the existing routing table with the supplied adapters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#routemappinghighlatencylowcpu-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#routemappinghighlatencylowcpu-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />