# GSF.Historian.MetadataProviders Namespace
 

Contains classes that allow the historian to collect its required point metadata definitions from a variety of sources.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_AdoMetadataProvider">AdoMetadataProvider</a></td><td>
Represents a provider of data to a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> from any ADO.NET based data store.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a></td><td>
Base class for a provider of updates to the data in a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_MetadataProviders">MetadataProviders</a></td><td>
A class that loads all <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">Metadata Provider</a> adapters.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater</a></td><td>
A class that can update data in a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_OleDbMetadataProvider">OleDbMetadataProvider</a></td><td>
Represents a provider of data to a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> from any OLE DB data store.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider">RestWebServiceMetadataProvider</a></td><td>
Represents a provider of data to a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> from a REST (Representational State Transfer) web service.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a></td><td>
Defines a provider of updates to the data in a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.</td></tr></table>&nbsp;
