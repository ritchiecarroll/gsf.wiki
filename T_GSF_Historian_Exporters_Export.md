# Export Class
 

A class with information that can be used by an exporter for exporting time-series data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Exporters.Export<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class Export
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class Export
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class Export
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Export =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.Export = function();

Type.createClass(
	'GSF.Historian.Exporters.Export');
```

The Export type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export__ctor">Export</a></td><td>
Initializes a new instance of the Export class.</td></tr></table>&nbsp;
<a href="#export-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a></td><td>
Gets or sets the name of the exporter (any <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> that implements the <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a> interface) responsible for processing the export.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Interval">Interval</a></td><td>
Gets or sets the interval (in seconds) at which the Export is to be processed if its <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> is <a href="T_GSF_Historian_Exporters_ExportType">Intervaled</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessError">LastProcessError</a></td><td>
Gets or sets any <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> encountered when the Export was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessResult">LastProcessResult</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Exporters_ExportProcessResult">ExportProcessResult</a> of the Export when it was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessTime">LastProcessTime</a></td><td>
Gets or sets the <a href="T_GSF_Units_Time">Time</a> it took to process the Export when it was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessTimestamp">LastProcessTimestamp</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> of when the Export was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Name">Name</a></td><td>
Gets or sets the name of the Export.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Records">Records</a></td><td>
Gets the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s whose time-series data is to be exported by the <a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Settings">Settings</a></td><td>
Gets the custom <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a>s used by the <a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a> of the Export.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Type">Type</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Exporters_ExportType">ExportType</a> of the Export.</td></tr></table>&nbsp;
<a href="#export-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_Equals">Equals</a></td><td>
Determines whether the current Export object is equal to *obj*.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_FindRecord">FindRecord</a></td><td>
Returns the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> for the specified *instance* and *identifier* from the <a href="P_GSF_Historian_Exporters_Export_Records">Records</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_FindRecords">FindRecords</a></td><td>
Returns the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s for the specified *instance* from the <a href="P_GSF_Historian_Exporters_Export_Records">Records</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_FindSetting">FindSetting</a></td><td>
Returns the <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> for the specified *settingName* from the <a href="P_GSF_Historian_Exporters_Export_Settings">Settings</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current Export object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_Export_ShouldProcess">ShouldProcess</a></td><td>
Determines if it is time to process the Export if its <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> is <a href="T_GSF_Historian_Exporters_ExportType">Intervaled</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#export-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#export-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br /><a href="T_GSF_Historian_Exporters_ExportRecord">GSF.Historian.Exporters.ExportRecord</a><br /><a href="T_GSF_Historian_Exporters_ExportSetting">GSF.Historian.Exporters.ExportSetting</a><br />