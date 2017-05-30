# GSF.Historian.DataServices Namespace
 

Contains classes that define the fundamental data web services for a historian.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataServices_DataService">DataService</a></td><td>
A base class for web service that can send and receive historian data over REST (Representational State Transfer) interface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataServices_DataServices">DataServices</a></td><td>
A class that loads all of the <a href="T_GSF_Historian_DataServices_IDataService">data web services</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataServices_MetadataService">MetadataService</a></td><td>
Represents a REST web service for historian metadata.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a></td><td>
Represents a container for <a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a>s that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a></td><td>
Represents a flattened <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a></td><td>
Represents a container for JSON serialized time-series data read request.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a></td><td>
Represents a container for <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>s that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a></td><td>
Represents a time-series data-point that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataServices_TimeSeriesDataService">TimeSeriesDataService</a></td><td>
Represents a REST web service for time-series data.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_DataServices_IDataService">IDataService</a></td><td>
Defines a web service that can send and receive historian data over REST (Representational State Transfer) interface.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_DataServices_IMetadataService">IMetadataService</a></td><td>
Defines a REST web service for historian metadata.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService</a></td><td>
Defines a REST web service for time-series data.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Historian_DataServices_DataFlowDirection">DataFlowDirection</a></td><td>
Indicates the direction in which data will be flowing from a web service.</td></tr></table>&nbsp;
