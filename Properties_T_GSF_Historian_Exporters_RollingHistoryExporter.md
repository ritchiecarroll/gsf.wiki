# RollingHistoryExporter Properties
 

The <a href="T_GSF_Historian_Exporters_RollingHistoryExporter">RollingHistoryExporter</a> type exposes the following members.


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
<a href="#rollinghistoryexporter-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RollingHistoryExporter">RollingHistoryExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />