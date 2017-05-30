# ExporterBase.RealTimeData Class
 

A class that can be used to save real-time time-series data for <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">Export</a>s of type <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Exporters.ExporterBase.RealTimeData<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected class RealTimeData
```

**VB**<br />
``` VB
Protected Class RealTimeData
```

**C++**<br />
``` C++
protected ref class RealTimeData
```

**F#**<br />
``` F#
type RealTimeData =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.RealTimeData = function();

Type.createClass(
	'GSF.Historian.Exporters.RealTimeData');
```

The ExporterBase.RealTimeData type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_RealTimeData__ctor">ExporterBase.RealTimeData</a></td><td>
Initializes a new instance of the ExporterBase.RealTimeData class.</td></tr></table>&nbsp;
<a href="#exporterbase.realtimedata-class">Back to Top</a>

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
<a href="#exporterbase.realtimedata-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Data">Data</a></td><td>
Gets or sets the real-time time-series data received by the <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Listener">Listener</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">Export</a></td><td>
Gets or sets the <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">Export</a> to which the <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Data">Data</a> belongs.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Listener">Listener</a></td><td>
Gets or sets the <a href="T_GSF_Historian_DataListener">DataListener</a> that provided the <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Data">Data</a>.</td></tr></table>&nbsp;
<a href="#exporterbase.realtimedata-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#exporterbase.realtimedata-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br /><a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">ExporterBase.RealTimeData.Export</a><br />