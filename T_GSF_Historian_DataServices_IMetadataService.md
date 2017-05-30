# IMetadataService Interface
 

Defines a REST web service for historian metadata.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface IMetadataService
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>
Public Interface IMetadataService
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface class IMetadataService
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>]
type IMetadataService =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.IMetadataService = function();
GSF.Historian.DataServices.IMetadataService.createInterface('GSF.Historian.DataServices.IMetadataService');
```

The IMetadataService type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadAllMetadataAsJson">ReadAllMetadataAsJson</a></td><td>
Reads all metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadAllMetadataAsXml">ReadAllMetadataAsXml</a></td><td>
Reads all metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadRangeMetadataAsJson">ReadRangeMetadataAsJson</a></td><td>
Reads a subset of metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadRangeMetadataAsXml">ReadRangeMetadataAsXml</a></td><td>
Reads a subset of metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadSelectMetadataAsJson">ReadSelectMetadataAsJson</a></td><td>
Reads a subset of metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_ReadSelectMetadataAsXml">ReadSelectMetadataAsXml</a></td><td>
Reads a subset of metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_WriteMetadataAsJson">WriteMetadataAsJson</a></td><td>
Writes *metadata* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_IMetadataService_WriteMetadataAsXml">WriteMetadataAsXml</a></td><td>
Writes *metadata* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr></table>&nbsp;
<a href="#imetadataservice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_DataServices_SerializableMetadata">GSF.Historian.DataServices.SerializableMetadata</a><br />