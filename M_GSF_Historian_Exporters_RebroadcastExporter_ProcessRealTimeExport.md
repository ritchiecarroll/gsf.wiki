# RebroadcastExporter.ProcessRealTimeExport Method 
 

Processes the *export* using the real-time *data*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ProcessRealTimeExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export,
	<a href="T_GSF_Historian_DataListener">DataListener</a> listener,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> data
)
```

**VB**<br />
``` VB
Protected Overrides Sub ProcessRealTimeExport ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>,
	listener As <a href="T_GSF_Historian_DataListener">DataListener</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessRealTimeExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export, 
	<a href="T_GSF_Historian_DataListener">DataListener</a>^ listener, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ data
) override
```

**F#**<br />
``` F#
abstract ProcessRealTimeExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        listener : <a href="T_GSF_Historian_DataListener">DataListener</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
override ProcessRealTimeExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        listener : <a href="T_GSF_Historian_DataListener">DataListener</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessRealTimeExport(export, listener, data);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> to be processed.</dd><dt>listener</dt><dd>Type: <a href="T_GSF_Historian_DataListener">GSF.Historian.DataListener</a><br /><a href="T_GSF_Historian_DataListener">DataListener</a> that provided the *data*.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />Real-time time-series data received by the *listener*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RebroadcastExporter">RebroadcastExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />