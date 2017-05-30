# ExporterBase Methods
 

The <a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a> type exposes the following members.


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
<a href="#exporterbase-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#exporterbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />