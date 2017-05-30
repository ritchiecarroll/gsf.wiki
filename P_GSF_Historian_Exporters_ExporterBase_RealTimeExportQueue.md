# ExporterBase.RealTimeExportQueue Property 
 

Gets the internal <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> used for processing <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a> defined as <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>> RealTimeExportQueue { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property RealTimeExportQueue As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of <a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>)
	Get
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>^>^ RealTimeExportQueue {
	<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>^>^ get ();
}
```

**F#**<br />
``` F#
member RealTimeExportQueue : <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_RealTimeExportQueue();

```


#### Property Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a>)

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />