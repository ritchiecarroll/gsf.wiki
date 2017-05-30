# CommonFrameHeader Class
 

Represents the common header for all BPA PDCstream frames of data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.BPAPDCstream.CommonFrameHeader<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class CommonFrameHeader
	Implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>), <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type CommonFrameHeader =  
    class
        interface <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.CommonFrameHeader = function();

Type.createClass(
	'GSF.PhasorProtocols.BPAPDCstream.CommonFrameHeader',
	null,
	<a href="T_GSF_Parsing_ICommonHeader_1">GSF.Parsing.ICommonHeader`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>);
```

The CommonFrameHeader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader__ctor_1">CommonFrameHeader(Byte)</a></td><td>
Creates a new CommonFrameHeader from specified parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader__ctor_2">CommonFrameHeader(SerializationInfo, StreamingContext)</a></td><td>
Creates a new CommonFrameHeader from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader__ctor">CommonFrameHeader(Boolean, Boolean, ConfigurationFrame, Byte[], Int32, Int32)</a></td><td>
Creates a new CommonFrameHeader from given *buffer*.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the common header portion of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_DataLength">DataLength</a></td><td>
Gets or sets the length of the data in the BPA PDCstream frame (i.e., the <a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FrameLength">FrameLength</a> minus the header length and checksum: <a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FrameLength">FrameLength</a> - 8).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FileType">FileType</a></td><td>
Gets or sets file type for this CommonFrameHeader used when frame is configuration frame and use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FileVersion">FileVersion</a></td><td>
Gets or sets file version for this CommonFrameHeader used when frame is configuration frame and use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FrameLength">FrameLength</a></td><td>
Gets or sets the BPA PDCstream frame length of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FrameRate">FrameRate</a></td><td>
Gets frame rate based on sample rate and sample interval for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FrameType">FrameType</a></td><td>
Gets the fundamental frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_PacketNumber">PacketNumber</a></td><td>
Gets or sets the BPA PDCstream packet number of this frame - set to 00 for configuration frame</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_PmuCount">PmuCount</a></td><td>
Gets or sets PMU count (i.e., number of cells) for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_PreTriggerRows">PreTriggerRows</a></td><td>
Gets or sets pre-trigger rows for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_RoughTimestamp">RoughTimestamp</a></td><td>
Gets rough timestamp, accuarate to the second, that can be used until configuration frame arrives.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_RowFlags">RowFlags</a></td><td>
Gets or sets row flags for this CommonFrameHeader when frame is a data frame and use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_RowLength">RowLength</a></td><td>
Gets or sets row length for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_SampleInterval">SampleInterval</a></td><td>
Gets or sets sample interval for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_SampleRate">SampleRate</a></td><td>
Gets or sets sample rate for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_SourceID">SourceID</a></td><td>
Gets or sets source ID for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_StartSample">StartSample</a></td><td>
Gets or sets start sample for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_State">State</a></td><td>
Gets or sets the parsing state for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TotalRows">TotalRows</a></td><td>
Gets or sets total number of data rows for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TriggerPMU">TriggerPMU</a></td><td>
Gets or sets trigger PMU number for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TriggerSample">TriggerSample</a></td><td>
Gets or sets trigger sample for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TriggerTime">TriggerTime</a></td><td>
Gets or sets trigger time for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TriggerType">TriggerType</a></td><td>
Gets or sets trigger type for the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_TypeID">TypeID</a></td><td>
Gets or sets the BPA PDCstream specific frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_UsePhasorDataFileFormat">UsePhasorDataFileFormat</a></td><td>
Gets or sets flag that determines if source data is in the Phasor Data File Format (i.e., a DST file).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_UserInformation">UserInformation</a></td><td>
Gets or sets free-form user information that can be added to the CommonFrameHeader object when use phasor file format is true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_WordCount">WordCount</a></td><td>
Gets or sets the BPA PDcstream word count.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_DstHeaderFixedLength">DstHeaderFixedLength</a></td><td>
Total fixed length of CommonFrameHeader for header in phasor file format data.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader_FixedLength">FixedLength</a></td><td>
Total fixed length of CommonFrameHeader, streaming data or data row in phasor file format data.</td></tr></table>&nbsp;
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
<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />