# GSF.Historian.Packets Namespace
 

Contains classes that define packet definitions used for transmission of data points and metadata.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a></td><td>
Base class for a binary packet received by a historian.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a></td><td>
Represents the common header information that is present in the binary image of all <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>s that implement the <a href="T_GSF_Historian_Packets_IPacket">IPacket</a> interface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketParser">PacketParser</a></td><td>
Represents a data parser that can parse binary data in to <a href="T_GSF_Historian_Packets_IPacket">IPacket</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType1">PacketType1</a></td><td>
Represents a packet to be used for sending single time-series data point to a historian for archival.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType101">PacketType101</a></td><td>
Represents a packet that can be used to send multiple time-series data points to a historian for archival.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a></td><td>
Represents time-series data transmitted in <a href="T_GSF_Historian_Packets_PacketType101">PacketType101</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType11">PacketType11</a></td><td>
Represents a packet to be used for requesting <a href="P_GSF_Historian_Files_StateRecord_Summary">Summary</a> for the <a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType2">PacketType2</a></td><td>
Represents a packet to be used for sending single time (expanded format) series data point to a historian for archival.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType3">PacketType3</a></td><td>
Represents a packet to be used for requesting <a href="P_GSF_Historian_Files_MetadataRecord_Summary">Summary</a> for the <a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType4">PacketType4</a></td><td>
Represents a packet to be used for requesting <a href="P_GSF_Historian_Files_MetadataRecord_Summary">Summary</a> for the <a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a> only if the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> has changed.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_PacketType5">PacketType5</a></td><td>
Represents a packet that can be used to query the status of a historian.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a></td><td>
Base class for a packet to be used for requesting information from a historian.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_Packets_IPacket">IPacket</a></td><td>
Defines a binary packet received by a historian.</td></tr></table>&nbsp;
