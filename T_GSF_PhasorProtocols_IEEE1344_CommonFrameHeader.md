# CommonFrameHeader Class
 

Represents the common header for all IEEE 1344 frames of data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.IEEE1344.CommonFrameHeader<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class CommonFrameHeader
	Implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a>), <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type CommonFrameHeader =  
    class
        interface <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.CommonFrameHeader = function();

Type.createClass(
	'GSF.PhasorProtocols.IEEE1344.CommonFrameHeader',
	null,
	<a href="T_GSF_Parsing_ICommonHeader_1">GSF.Parsing.ICommonHeader`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>);
```

The CommonFrameHeader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader__ctor_1">CommonFrameHeader(Byte[], Int32)</a></td><td>
Creates a new CommonFrameHeader from given *buffer*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader__ctor_2">CommonFrameHeader(SerializationInfo, StreamingContext)</a></td><td>
Creates a new CommonFrameHeader from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader__ctor">CommonFrameHeader(FrameType, Ticks)</a></td><td>
Creates a new CommonFrameHeader from specified parameters.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the common header portion of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_DataLength">DataLength</a></td><td>
Gets or sets the length of the data in the IEEE 1344 frame (i.e., the <a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a> minus the header length and checksum: <a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a> - 8).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameCount">FrameCount</a></td><td>
Gets or sets the total frame count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameImages">FrameImages</a></td><td>
Gets or sets reference to a <a href="T_GSF_PhasorProtocols_IEEE1344_FrameImageCollector">FrameImageCollector</a> associated the IEEE 1344 frame, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a></td><td>
Gets or sets the entire length of the IEEE 1344 frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameType">FrameType</a></td><td>
Gets the fundamental frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_IsFirstFrame">IsFirstFrame</a></td><td>
Gets or sets flag from that determines if this is the first frame image in a series of images representing an entire frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_IsLastFrame">IsLastFrame</a></td><td>
Gets or sets flag that determines if this is the last frame image in a series of images representing an entire frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_SampleCount">SampleCount</a></td><td>
Gets or sets the sample number (i.e., frame count) of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_State">State</a></td><td>
Gets or sets the parsing state for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_TimeTag">TimeTag</a></td><td>
Gets the timestamp of this frame in NTP format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_TypeID">TypeID</a></td><td>
Gets or sets the IEEE 1344 specific frame type of this frame.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_ChecksumIsValid">ChecksumIsValid</a></td><td>
Validates the CRC-CCITT for the specified IEEE 1344 buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FixedLength">FixedLength</a></td><td>
Total fixed length of CommonFrameHeader.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />