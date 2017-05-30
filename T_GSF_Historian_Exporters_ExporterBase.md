# ExporterBase Class
 

Base class for an exporter of real-time time-series data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Exporters.ExporterBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_CsvExporter">GSF.Historian.Exporters.CsvExporter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_RawDataExporter">GSF.Historian.Exporters.RawDataExporter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_RebroadcastExporter">GSF.Historian.Exporters.RebroadcastExporter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_RollingHistoryExporter">GSF.Historian.Exporters.RollingHistoryExporter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_XmlExporter">GSF.Historian.Exporters.XmlExporter</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ExporterBase : <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public MustInherit Class ExporterBase
	Implements <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class ExporterBase abstract : <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ExporterBase =  
    class
        interface <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.ExporterBase = function();

Type.createClass(
	'GSF.Historian.Exporters.ExporterBase',
	null,
	<a href="T_GSF_Historian_Exporters_IExporter">GSF.Historian.Exporters.IExporter</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The ExporterBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase__ctor">ExporterBase</a></td><td>
Initializes a new instance of the exporter.</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportAddedHandler">ExportAddedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when a new <a href="T_GSF_Historian_Exporters_Export">Export</a> is added to the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportRemovedHandler">ExportRemovedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when an existing <a href="T_GSF_Historian_Exporters_Export">Export</a> is removed from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a></td><td>
Gets the <a href="T_GSF_Historian_Exporters_Export">Export</a>s associated with the exporter.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportUpdatedHandler">ExportUpdatedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when an existing <a href="T_GSF_Historian_Exporters_Export">Export</a> from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a> is updated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a></td><td>
Gets the <a href="T_GSF_Historian_DataListener">DataListener</a>s providing real-time time-series data to the exporter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Name">Name</a></td><td>
Gets or sets the name of the exporter.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_RealTimeExportQueue">RealTimeExportQueue</a></td><td>
Gets the internal <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> used for processing <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a> defined as <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_DatasetTemplate">DatasetTemplate</a></td><td>
Returns a template <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> that can be used for storing time-series data in a tabular format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the exporter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the exporter and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Equals">Equals</a></td><td>
Determines whether the current exporter object is equal to *obj*.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the exporter is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_FindExport">FindExport</a></td><td>
Returns the <a href="T_GSF_Historian_Exporters_Export">Export</a> for the specified *exportName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_FindListener">FindListener</a></td><td>
Returns the <a href="T_GSF_Historian_DataListener">DataListener</a> for the specified *listenerName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetExportData">GetExportData</a></td><td>
Returns the current time-series data for the specified *export* organized by listener.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetExportDataAsDataset">GetExportDataAsDataset</a></td><td>
Returns the current time-series data for the specified *export* in a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current exporter object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnExportProcessed">OnExportProcessed</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnExportProcessException">OnExportProcessException</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_ProcessExport_1">ProcessExport(String)</a></td><td>
Processes <a href="T_GSF_Historian_Exporters_Export">Export</a> with the specified *exportName*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_ProcessExport">ProcessExport(Export)</a></td><td>
When overridden in a derived class, processes the *export* using the current <a href="P_GSF_Historian_DataListener_Data">Data</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_ProcessRealTimeData">ProcessRealTimeData</a></td><td>
Handles the <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event for all the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_ProcessRealTimeExport">ProcessRealTimeExport</a></td><td>
When overridden in a derived class, processes the *export* using the real-time *data*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a></td><td>
Occurs when the exporter finishes processing an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a></td><td>
Occurs when the exporter fails to process an <a href="T_GSF_Historian_Exporters_Export">Export</a> due to an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the exporter want to provide a status update.</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Exporters_ExporterBase_FileLockWaitTime">FileLockWaitTime</a></td><td>
Number of seconds to wait to obtain a write lock on a file.</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#exporterbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br /><a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_DataListener">GSF.Historian.DataListener</a><br />