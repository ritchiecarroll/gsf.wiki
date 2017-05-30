# CommonFrameHeader Class
 

Represents the common header for all IEC 61850-90-5 frames of data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.IEC61850_90_5.CommonFrameHeader<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class CommonFrameHeader
	Implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>), <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class CommonFrameHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type CommonFrameHeader =  
    class
        interface <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.CommonFrameHeader = function();

Type.createClass(
	'GSF.PhasorProtocols.IEC61850_90_5.CommonFrameHeader',
	null,
	<a href="T_GSF_Parsing_ICommonHeader_1">GSF.Parsing.ICommonHeader`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>);
```

The CommonFrameHeader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader__ctor_2">CommonFrameHeader(SerializationInfo, StreamingContext)</a></td><td>
Creates a new CommonFrameHeader from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader__ctor">CommonFrameHeader(ConfigurationFrame, FrameType, UInt16, Ticks, String, Int32, UInt32)</a></td><td>
Creates a new CommonFrameHeader from specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader__ctor_1">CommonFrameHeader(ConfigurationFrame, Boolean, Boolean, Boolean, Boolean, Boolean, AngleFormat, Byte[], Int32, Int32)</a></td><td>
Creates a new CommonFrameHeader from given *buffer*.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_AsduCount">AsduCount</a></td><td>
Gets or sets number of ASDUs in this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_AsduLength">AsduLength</a></td><td>
Gets or sets ASDU length in this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the common header portion of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current configuration frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_ConfigurationRevision">ConfigurationRevision</a></td><td>
Gets or sets configuration revision;</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_DataLength">DataLength</a></td><td>
Gets or sets the length of the data in the IEC 61850-90-5 frame (i.e., the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameLength">FrameLength</a> minus the header length and checksum: <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameLength">FrameLength</a> - 8).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FractionOfSecond">FractionOfSecond</a></td><td>
Gets the IEC 61850-90-5 fraction of second.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameLength">FrameLength</a></td><td>
Gets or sets the IEC 61850-90-5 frame length of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameType">FrameType</a></td><td>
Gets the fundamental frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_GuessConfiguration">GuessConfiguration</a></td><td>
Gets or sets flag that determines if system should try to guess at a possible configuration given payload size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_IDCode">IDCode</a></td><td>
Gets or sets the IEC 61850-90-5 ID code of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_IgnoreSampleSizeValidationFailures">IgnoreSampleSizeValidationFailures</a></td><td>
Gets or sets flag that determines if system should ignore sample size validation errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_IgnoreSignatureValidationFailures">IgnoreSignatureValidationFailures</a></td><td>
Gets or sets flag that determines if system should ignore checksum signature validation errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_KeyID">KeyID</a></td><td>
Gets or sets key ID - lookup into table of current keys.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_Length">Length</a></td><td>
Gets the IEC 61850-90-5 frame header length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_MsvID">MsvID</a></td><td>
Gets or sets the MSVID to be used by IEC 61850-90-5 data frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_PacketNumber">PacketNumber</a></td><td>
Gets or sets packet number of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_ParseRedundantASDUs">ParseRedundantASDUs</a></td><td>
Gets or sets flag that determines if system should expose redundantly parsed ASDUs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_PhasorAngleFormat">PhasorAngleFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_PublishFrame">PublishFrame</a></td><td>
Gets or sets delegate to method used to publish new frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_SecondOfCentury">SecondOfCentury</a></td><td>
Gets the IEC 61850-90-5 second of century.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_SecurityAlgorithm">SecurityAlgorithm</a></td><td>
Gets or sets security algorithm used by IEC61850-90-5 data frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_SignatureAlgorithm">SignatureAlgorithm</a></td><td>
Gets or sets signature algorithm used by IEC61850-90-5 data frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_SpduLength">SpduLength</a></td><td>
Gets SPDU length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_State">State</a></td><td>
Gets or sets the parsing state for the CommonFrameHeader object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_Timebase">Timebase</a></td><td>
Gets or sets the IEC 61850-90-5 resolution of fractional time stamps.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TimeQualityFlags">TimeQualityFlags</a></td><td>
Gets or sets the IEC 61850-90-5 <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TimeQualityFlags">TimeQualityFlags</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a></td><td>
Gets or sets the IEC 61850-90-5 <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of this CommonFrameHeader.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TimeTag">TimeTag</a></td><td>
Gets time as a <a href="T_GSF_UnixTimeTag">UnixTimeTag</a> representing seconds of current <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_Timestamp">Timestamp</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_TypeID">TypeID</a></td><td>
Gets or sets the IEC 61850-90-5 specific frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_UseETRConfiguration">UseETRConfiguration</a></td><td>
Gets or sets flag that determines if system should find associated ETR file using MSVID with same name for configuration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_Version">Version</a></td><td>
Gets or sets the IEC 61850-90-5 version of this frame.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FixedLength">FixedLength</a></td><td>
Total fixed length of CommonFrameHeader for IEEE C37.118 frames.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_IECFixedLength">IECFixedLength</a></td><td>
Total fixed length of CommonFrameHeader for IEC 61850-90-5 data frames.</td></tr></table>&nbsp;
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
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />