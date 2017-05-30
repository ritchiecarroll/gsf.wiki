# PacketType4 Class
 

Represents a packet to be used for requesting <a href="P_GSF_Historian_Files_MetadataRecord_Summary">Summary</a> for the <a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a> only if the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> has changed.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketBase">GSF.Historian.Packets.PacketBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_QueryPacketBase">GSF.Historian.Packets.QueryPacketBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Packets.PacketType4<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PacketType4 : <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>
```

**VB**<br />
``` VB
Public Class PacketType4
	Inherits <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>
```

**C++**<br />
``` C++
public ref class PacketType4 : public <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>
```

**F#**<br />
``` F#
type PacketType4 =  
    class
        inherit <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Packets.PacketType4 = function();

Type.createClass(
	'GSF.Historian.Packets.PacketType4',
	<a href="T_GSF_Historian_Packets_QueryPacketBase">GSF.Historian.Packets.QueryPacketBase</a>);
```

The PacketType4 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_PacketType4__ctor">PacketType4()</a></td><td>
Initializes a new instance of the PacketType4 class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_PacketType4__ctor_1">PacketType4(Byte[], Int32, Int32)</a></td><td>
Initializes a new instance of the PacketType4 class.</td></tr></table>&nbsp;
<a href="#packettype4-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can queued for publication or should be processed immediately.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_Archive">Archive</a></td><td>
Gets or sets the current <a href="T_GSF_Historian_IArchive">IArchive</a>.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_QueryPacketBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.
 (Inherited from <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_CommonHeader">CommonHeader</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> for the packet.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_PreProcessHandler">PreProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that pre-processes the packet.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_ProcessHandler">ProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that processes the packet.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a></td><td>
Gets a list of historian identifiers whose information is being requested.
 (Inherited from <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_Source">Source</a></td><td>
Gets or sets the data source identifier of the frame image.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_TypeID">TypeID</a></td><td>
Gets or sets the numeric identifier for the packet type.
 (Inherited from <a href="T_GSF_Historian_Packets_PacketBase">PacketBase</a>.)</td></tr></table>&nbsp;
<a href="#packettype4-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_QueryPacketBase_ExtractTimeSeriesData">ExtractTimeSeriesData</a></td><td>
Extracts time-series data from the query packet type.
 (Inherited from <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_QueryPacketBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a> and copies it into the given buffer, for <a href="P_GSF_Historian_Packets_QueryPacketBase_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_QueryPacketBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes the query packet from the specified *buffer*.
 (Inherited from <a href="T_GSF_Historian_Packets_QueryPacketBase">QueryPacketBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Packets_PacketType4_Process">Process</a></td><td>
Processes PacketType4.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#packettype4-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#packettype4-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />