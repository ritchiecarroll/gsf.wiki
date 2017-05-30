# Export Properties
 

The <a href="T_GSF_Historian_Exporters_Export">Export</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a></td><td>
Gets or sets the name of the exporter (any <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> that implements the <a href="T_GSF_Historian_Exporters_IExporter">IExporter</a> interface) responsible for processing the export.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Interval">Interval</a></td><td>
Gets or sets the interval (in seconds) at which the <a href="T_GSF_Historian_Exporters_Export">Export</a> is to be processed if its <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> is <a href="T_GSF_Historian_Exporters_ExportType">Intervaled</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessError">LastProcessError</a></td><td>
Gets or sets any <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> encountered when the <a href="T_GSF_Historian_Exporters_Export">Export</a> was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessResult">LastProcessResult</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Exporters_ExportProcessResult">ExportProcessResult</a> of the <a href="T_GSF_Historian_Exporters_Export">Export</a> when it was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessTime">LastProcessTime</a></td><td>
Gets or sets the <a href="T_GSF_Units_Time">Time</a> it took to process the <a href="T_GSF_Historian_Exporters_Export">Export</a> when it was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_LastProcessTimestamp">LastProcessTimestamp</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> of when the <a href="T_GSF_Historian_Exporters_Export">Export</a> was last processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Name">Name</a></td><td>
Gets or sets the name of the <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Records">Records</a></td><td>
Gets the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s whose time-series data is to be exported by the <a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Settings">Settings</a></td><td>
Gets the custom <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a>s used by the <a href="P_GSF_Historian_Exporters_Export_Exporter">Exporter</a> of the <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Exporters_Export_Type">Type</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Exporters_ExportType">ExportType</a> of the <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr></table>&nbsp;
<a href="#export-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />