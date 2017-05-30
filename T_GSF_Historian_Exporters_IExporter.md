# IExporter Interface
 

Defines an exporter of real-time time-series data.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IExporter : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Interface IExporter
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public interface class IExporter : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IExporter =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.IExporter = function();
GSF.Historian.Exporters.IExporter.createInterface('GSF.Historian.Exporters.IExporter');
```

The IExporter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_IExporter_Exports">Exports</a></td><td>
Gets the <a href="T_GSF_Historian_Exporters_Export">Export</a>s associated with the exporter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_IExporter_Listeners">Listeners</a></td><td>
Gets the <a href="T_GSF_Historian_DataListener">DataListener</a>s providing real-time time-series data to the exporter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_IExporter_Name">Name</a></td><td>
Gets or sets the name of the exporter.</td></tr></table>&nbsp;
<a href="#iexporter-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Exporters_IExporter_ProcessExport">ProcessExport</a></td><td>
Causes the <a href="T_GSF_Historian_Exporters_Export">Export</a> with the specified *exportName* to be processed.</td></tr></table>&nbsp;
<a href="#iexporter-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_IExporter_ExportProcessed">ExportProcessed</a></td><td>
Occurs when the exporter finishes processing an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_IExporter_ExportProcessException">ExportProcessException</a></td><td>
Occurs when the exporter fails to process an <a href="T_GSF_Historian_Exporters_Export">Export</a> due to an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Exporters_IExporter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the exporter want to provide a status update.</td></tr></table>&nbsp;
<a href="#iexporter-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br /><a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_DataListener">GSF.Historian.DataListener</a><br />