# RoutingTablesAdaptersList Class
 

Indicates how the <a href="T_GSF_TimeSeries_Adapters_RoutingTables">RoutingTables</a> have changed from one route calculation to another.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Adapters.RoutingTablesAdaptersList<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RoutingTablesAdaptersList
```

**VB**<br />
``` VB
Public Class RoutingTablesAdaptersList
```

**C++**<br />
``` C++
public ref class RoutingTablesAdaptersList
```

**F#**<br />
``` F#
type RoutingTablesAdaptersList =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.RoutingTablesAdaptersList = function();

Type.createClass(
	'GSF.TimeSeries.Adapters.RoutingTablesAdaptersList');
```

The RoutingTablesAdaptersList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList__ctor">RoutingTablesAdaptersList</a></td><td>
Creates a RoutingTablesAdaptersList</td></tr></table>&nbsp;
<a href="#routingtablesadapterslist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#routingtablesadapterslist-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_ExistingAdapter">ExistingAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that existed in the old route calculation, and also exist in the new route calculation.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAdapter">NewAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that did NOT existed in the old route calculation, but do exist in the new route calculation.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAndExistingAdapters">NewAndExistingAdapters</a></td><td>
A union of <a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAdapter">NewAdapter</a> with <a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_ExistingAdapter">ExistingAdapter</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_OldAdapter">OldAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that existed in the old route calculation, but do NOT exist in the new route calculation.</td></tr></table>&nbsp;
<a href="#routingtablesadapterslist-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#routingtablesadapterslist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />