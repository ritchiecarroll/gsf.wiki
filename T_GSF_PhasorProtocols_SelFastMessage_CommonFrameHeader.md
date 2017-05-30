# CommonFrameHeader Class
 

Represents the common header for all SEL Fast Message frames of data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_CommonHeaderBase_1">GSF.Parsing.CommonHeaderBase</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.SelFastMessage.CommonFrameHeader<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class CommonFrameHeader : <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class CommonFrameHeader
	Inherits <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
	Implements <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class CommonFrameHeader : public <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type CommonFrameHeader =  
    class
        inherit <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.CommonFrameHeader = function();

Type.createClass(
	'GSF.PhasorProtocols.SelFastMessage.CommonFrameHeader',
	<a href="T_GSF_Parsing_CommonHeaderBase_1">GSF.Parsing.CommonHeaderBase`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>);
```

The CommonFrameHeader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader__ctor_1">CommonFrameHeader(Byte[], Int32)</a></td><td>
Creates a new CommonFrameHeader from given *buffer*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader__ctor_2">CommonFrameHeader(SerializationInfo, StreamingContext)</a></td><td>
Creates a new CommonFrameHeader from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader__ctor">CommonFrameHeader(FrameSize, Ticks)</a></td><td>
Creates a new CommonFrameHeader from specified parameters.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the common header portion of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_DataLength">DataLength</a></td><td>
Gets the length of the data in the SEL Fast Message frame (i.e., the <a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_FrameSize">FrameSize</a> minus the <a href="F_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_HeaderLength">HeaderLength</a> and checksum) of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_FrameSize">FrameSize</a></td><td>
Gets or sets the SEL Fast Message frame size of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_IDCode">IDCode</a></td><td>
Gets or sets the SEL Fast Message destination address (PMADDR setting) of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_RegisterCount">RegisterCount</a></td><td>
Gets the SEL Fast Message register count of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_SampleNumber">SampleNumber</a></td><td>
Gets the SEL Fast Message sample number of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_SecondOfCentury">SecondOfCentury</a></td><td>
Gets the SEL Fast Message second of century of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_State">State</a></td><td>
Gets or sets any additional state information that might be needed for parsing.
 (Inherited from <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase(TTypeIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_TimeTag">TimeTag</a></td><td>
Gets the timestamp of this frame in NTP format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_TypeID">TypeID</a></td><td>
Gets or sets the identifier used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to be parsed.
 (Inherited from <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase(TTypeIdentifier)</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_FixedLength">FixedLength</a></td><td>
Total fixed length of CommonFrameHeader.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_HeaderLength">HeaderLength</a></td><td>
Total header length of CommonFrameHeader.</td></tr></table>&nbsp;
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
<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />