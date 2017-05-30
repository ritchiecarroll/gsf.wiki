# StatisticsExporter Class
 

Represents an exporter that can export the <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> in CSV or XML format to a file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_ExporterBase">GSF.Historian.Exporters.ExporterBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Exporters_RawDataExporter">GSF.Historian.Exporters.RawDataExporter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Exporters.StatisticsExporter<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class StatisticsExporter : <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>
```

**VB**<br />
``` VB
Public Class StatisticsExporter
	Inherits <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>
```

**C++**<br />
``` C++
public ref class StatisticsExporter : public <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>
```

**F#**<br />
``` F#
type StatisticsExporter =  
    class
        inherit <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.StatisticsExporter = function();

Type.createClass(
	'GSF.Historian.Exporters.StatisticsExporter',
	<a href="T_GSF_Historian_Exporters_RawDataExporter">GSF.Historian.Exporters.RawDataExporter</a>);
```

The StatisticsExporter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_StatisticsExporter__ctor">StatisticsExporter()</a></td><td>
Initializes a new instance of the StatisticsExporter class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_StatisticsExporter__ctor_1">StatisticsExporter(String)</a></td><td>
Initializes a new instance of the StatisticsExporter class.</td></tr></table>&nbsp;
<a href="#statisticsexporter-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportAddedHandler">ExportAddedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when a new <a href="T_GSF_Historian_Exporters_Export">Export</a> is added to the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportRemovedHandler">ExportRemovedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when an existing <a href="T_GSF_Historian_Exporters_Export">Export</a> is removed from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a></td><td>
Gets the <a href="T_GSF_Historian_Exporters_Export">Export</a>s associated with the exporter.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_ExportUpdatedHandler">ExportUpdatedHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when an existing <a href="T_GSF_Historian_Exporters_Export">Export</a> from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a> is updated.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a></td><td>
Gets the <a href="T_GSF_Historian_DataListener">DataListener</a>s providing real-time time-series data to the exporter.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_Name">Name</a></td><td>
Gets or sets the name of the exporter.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Exporters_ExporterBase_RealTimeExportQueue">RealTimeExportQueue</a></td><td>
Gets the internal <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> used for processing <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a> defined as <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr></table>&nbsp;
<a href="#statisticsexporter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the exporter.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the exporter and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Equals">Equals</a></td><td>
Determines whether the current exporter object is equal to *obj*.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the exporter is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_FindExport">FindExport</a></td><td>
Returns the <a href="T_GSF_Historian_Exporters_Export">Export</a> for the specified *exportName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_FindListener">FindListener</a></td><td>
Returns the <a href="T_GSF_Historian_DataListener">DataListener</a> for the specified *listenerName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_RawDataExporter_GetBufferedData">GetBufferedData</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> containing the buffered real-time time-series data.
 (Inherited from <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetExportData">GetExportData</a></td><td>
Returns the current time-series data for the specified *export* organized by listener.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetExportDataAsDataset">GetExportDataAsDataset</a></td><td>
Returns the current time-series data for the specified *export* in a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current exporter object.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_StatisticsExporter_GetStatistics">GetStatistics</a></td><td>
Returns the calculated <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> from buffered data of the specified *export*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnExportProcessed">OnExportProcessed</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a> event.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnExportProcessException">OnExportProcessException</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a> event.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_ExporterBase_ProcessExport_1">ProcessExport(String)</a></td><td>
Processes <a href="T_GSF_Historian_Exporters_Export">Export</a> with the specified *exportName*.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_StatisticsExporter_ProcessExport">ProcessExport(Export)</a></td><td>
Processes the *export* using the current <a href="P_GSF_Historian_DataListener_Data">Data</a>.
 (Overrides <a href="M_GSF_Historian_Exporters_RawDataExporter_ProcessExport">RawDataExporter.ProcessExport(Export)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_RawDataExporter_ProcessRealTimeData">ProcessRealTimeData</a></td><td>
Handles the <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event for all the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Exporters_StatisticsExporter_ProcessRealTimeExport">ProcessRealTimeExport</a></td><td>
Processes the *export* using the real-time *data*.
 (Overrides <a href="M_GSF_Historian_Exporters_RawDataExporter_ProcessRealTimeExport">RawDataExporter.ProcessRealTimeExport(Export, DataListener, IList(IDataPoint))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#statisticsexporter-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a></td><td>
Occurs when the exporter finishes processing an <a href="T_GSF_Historian_Exporters_Export">Export</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a></td><td>
Occurs when the exporter fails to process an <a href="T_GSF_Historian_Exporters_Export">Export</a> due to an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the exporter want to provide a status update.
 (Inherited from <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a>.)</td></tr></table>&nbsp;
<a href="#statisticsexporter-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#statisticsexporter-class">Back to Top</a>

## Examples
Definition of a sample <a href="T_GSF_Historian_Exporters_Export">Export</a> that can be processed by StatisticsExporter: 
```
<?xml version="1.0" encoding="utf-16"?>
<Export xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Name>StatisticsExporte</Name>
  <Type>Intervaled</Type>
  <Interval>10</Interval>
  <Exporter>StatisticsExporter</Exporter>
  <Settings>
    <ExportSetting>
      <Name>OutputFile</Name>
      <Value>\\trotibco\XML\EIRA.xml</Value>
    </ExportSetting>
    <ExportSetting>
      <Name>OutputFormat</Name>
      <Value>XML</Value>
    </ExportSetting>    
    <ExportSetting>
      <Name>FilterClause</Name>
      <Value>Value&gt;=59 And Value&lt;=61</Value>
    </ExportSetting>
    <ExportSetting>
      <Name>SlopeThreshold</Name>
      <Value>.9</Value>
    </ExportSetting>
  </Settings>
  <Records>
    <ExportRecord>
      <Instance>P1</Instance>
      <Identifier>1285</Identifier>
    </ExportRecord>    
    <ExportRecord>
      <Instance>P2</Instance>
      <Identifier>3173</Identifier>
    </ExportRecord>    
    <ExportRecord>
      <Instance>P3</Instance>
      <Identifier>1838</Identifier>
    </ExportRecord>    
 </Records>
</Export>
```

Description of custom settings required by StatisticsExporter in an <a href="T_GSF_Historian_Exporters_Export">Export</a>:
&nbsp;<table><tr><th>Setting Name</th><th>Setting Description</th></tr><tr><td>OutputFile</td><td>Name of the CSV or XML file (including path) where export data is to be written.</td></tr><tr><td>OutputFormat</td><td>Format (CSV or XML) in which export data is to be written to the output file.</td></tr><tr><td>FilterClause (Optional)</td><td>SQL-like expression to be used for limiting the data included in the calculation.</td></tr><tr><td>SlopeThreshold (Optional)</td><td>Floating point value to be used for eliminating data with a slope exceeding the specified threshold.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br /><a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br />