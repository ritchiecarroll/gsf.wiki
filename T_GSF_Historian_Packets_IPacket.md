# IPacket Interface
 

Defines a binary packet received by a historian.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IPacket : <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, 
	<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Interface IPacket
	Inherits <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>), <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>), 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public interface class IPacket : <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, 
	<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type IPacket =  
    interface
        interface <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>>
        interface <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Packets.IPacket = function();
GSF.Historian.Packets.IPacket.createInterface('GSF.Historian.Packets.IPacket');
```

The IPacket type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportFrameImage_1_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can queued for publication or should be processed immediately.
 (Inherited from <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_IPacket_Archive">Archive</a></td><td>
Gets or sets the current <a href="T_GSF_Historian_IArchive">IArchive</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportFrameImage_1_CommonHeader">CommonHeader</a></td><td>
Gets or sets current <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a>.
 (Inherited from <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_IPacket_PreProcessHandler">PreProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that pre-processes the packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_IPacket_ProcessHandler">ProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that processes the packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2_Source">Source</a></td><td>
Gets or sets the data source identifier of the frame image.
 (Inherited from <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage(TSourceIdentifier, TTypeIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportFrameImage_1_TypeID">TypeID</a></td><td>
Gets the identifier that can be used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.
 (Inherited from <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier)</a>.)</td></tr></table>&nbsp;
<a href="#ipacket-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_IPacket_ExtractTimeSeriesData">ExtractTimeSeriesData</a></td><td>
Extracts time-series data from the packet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#ipacket-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_ParseBinaryImageFromStream">ParseBinaryImageFromStream</a></td><td>
Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr></table>&nbsp;
<a href="#ipacket-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />