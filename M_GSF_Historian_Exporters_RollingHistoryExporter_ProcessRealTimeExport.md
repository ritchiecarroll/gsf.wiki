# RollingHistoryExporter.ProcessRealTimeExport Method 
 

Processes the *export* using the real-time *data*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
protected override void ProcessRealTimeExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export,
	<a href="T_GSF_Historian_DataListener">DataListener</a> listener,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> data
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Protected Overrides Sub ProcessRealTimeExport ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>,
	listener As <a href="T_GSF_Historian_DataListener">DataListener</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual void ProcessRealTimeExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export, 
	<a href="T_GSF_Historian_DataListener">DataListener</a>^ listener, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ data
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract ProcessRealTimeExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        listener : <a href="T_GSF_Historian_DataListener">DataListener</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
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

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Always</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RollingHistoryExporter">RollingHistoryExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />