# PacketBase Class
 

Base class for a binary packet received by a historian.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Packets.PacketBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketType1">GSF.Historian.Packets.PacketType1</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketType101">GSF.Historian.Packets.PacketType101</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketType2">GSF.Historian.Packets.PacketType2</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketType5">GSF.Historian.Packets.PacketType5</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_QueryPacketBase">GSF.Historian.Packets.QueryPacketBase</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class PacketBase : <a href="T_GSF_Historian_Packets_IPacket">IPacket</a>, 
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public MustInherit Class PacketBase
	Implements <a href="T_GSF_Historian_Packets_IPacket">IPacket</a>, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>), 
	<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>), <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class PacketBase abstract : <a href="T_GSF_Historian_Packets_IPacket">IPacket</a>, 
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type PacketBase =  
    class
        interface <a href="T_GSF_Historian_Packets_IPacket">IPacket</a>
        interface <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>>
        interface <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Packets.PacketBase = function();

Type.createClass(
	'GSF.Historian.Packets.PacketBase',
	null,
	<a href="T_GSF_Historian_Packets_IPacket">GSF.Historian.Packets.IPacket</a>,
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">GSF.Parsing.ISupportSourceIdentifiableFrameImage`2</a>,
	<a href="T_GSF_Parsing_ISupportFrameImage_1">GSF.Parsing.ISupportFrameImage`1</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The PacketBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Packets_PacketBase__ctor">PacketBase</a></td><td>
Initializes a new instance of the packet.</td></tr></table>&nbsp;
<a href="#packetbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can queued for publication or should be processed immediately.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_Archive">Archive</a></td><td>
Gets or sets the current <a href="T_GSF_Historian_IArchive">IArchive</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the packet's binary representation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_CommonHeader">CommonHeader</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> for the packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_PreProcessHandler">PreProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that pre-processes the packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_ProcessHandler">ProcessHandler</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that processes the packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_Source">Source</a></td><td>
Gets or sets the data source identifier of the frame image.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Packets_PacketBase_TypeID">TypeID</a></td><td>
Gets or sets the numeric identifier for the packet type.</td></tr></table>&nbsp;
<a href="#packetbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_PacketBase_ExtractTimeSeriesData">ExtractTimeSeriesData</a></td><td>
Extracts time-series data from the packet.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_PacketBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the packet and copies it into the given buffer, for <a href="P_GSF_Historian_Packets_PacketBase_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Packets_PacketBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes packet by parsing the specified *buffer* containing a binary image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#packetbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Packets_PacketBase_FixedLength">FixedLength</a></td><td>
Specifies the number of bytes in the binary image of the packet.</td></tr></table>&nbsp;
<a href="#packetbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_ParseBinaryImageFromStream">ParseBinaryImageFromStream</a></td><td>
Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr></table>&nbsp;
<a href="#packetbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br /><a href="T_GSF_Historian_Packets_IPacket">GSF.Historian.Packets.IPacket</a><br />