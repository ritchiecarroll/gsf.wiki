# GSF.Historian.Exporters Namespace
 

Contains classes used for automating data exports in a variety of formats.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_CsvExporter">CsvExporter</a></td><td>
Represents an exporter that can export the current time-series data in CSV format to a file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_DataMonitorExporter">DataMonitorExporter</a></td><td>
Represents an exporter that can export real-time time-series data over a TCP server socket.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Exporters_Export">Export</a></td><td>
A class with information that can be used by an exporter for exporting time-series data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase</a></td><td>
Base class for an exporter of real-time time-series data.</td></tr><tr><td>![Protected class](media/protclass.gif "Protected class")</td><td><a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a></td><td>
A class that can be used to save real-time time-series data for <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">Export</a>s of type <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a></td><td>
A class that can be used to define the time-series data to be exported for an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a></td><td>
A class that can be used to add custom settings to an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Exporters_FileHelper">FileHelper</a></td><td>
A class with helper methods for file related operations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter</a></td><td>
Represents an exporter that can export real-time time-series data in CSV or XML format to a file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_RebroadcastExporter">RebroadcastExporter</a></td><td>
Represents an exporter that can export real-time time-series data using TCP or UDP to a listening <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_RollingHistoryExporter">RollingHistoryExporter</a></td><td>
Represents an exporter that can export current and runtime historic time-series data in CSV or XML format to a file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_StatisticsExporter">StatisticsExporter</a></td><td>
Represents an exporter that can export the <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> in CSV or XML format to a file.</td></tr><tr><td>![Protected class](media/protclass.gif "Protected class")</td><td><a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a></td><td>
A class for calculating the MIN, MAX and AVG of time-series data over a period of time.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_Exporters_XmlExporter">XmlExporter</a></td><td>
Represents an exporter that can export the current time-series data in XML format to a file.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_Exporters_IExporter">IExporter</a></td><td>
Defines an exporter of real-time time-series data.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Historian_Exporters_ExportProcessResult">ExportProcessResult</a></td><td>
Indicates the processing result of an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Historian_Exporters_ExportType">ExportType</a></td><td>
Indicates the processing frequency of an <a href="T_GSF_Historian_Exporters_Export">Export</a>.</td></tr></table>&nbsp;
