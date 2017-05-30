# ConfigurationFrame1 Class
 

Represents the IEEE C37.118 implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>, type 1, that can be sent or received.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">GSF.PhasorProtocols.ChannelFrameBase</a>(<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">GSF.PhasorProtocols.ConfigurationFrameBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1Draft6">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1Draft6</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame2</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame3">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame3</a><br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class ConfigurationFrame1 : <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>, 
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class ConfigurationFrame1
	Inherits <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>
	Implements <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(Of <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>), 
	<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a>(Of <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>), <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class ConfigurationFrame1 : public <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>, 
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ConfigurationFrame1 =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>
        interface <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>
        interface <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1 = function();

Type.createClass(
	'GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1',
	<a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">GSF.PhasorProtocols.ConfigurationFrameBase</a>,
	<a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">GSF.Parsing.ISupportSourceIdentifiableFrameImage`2</a>,
	<a href="T_GSF_Parsing_ISupportFrameImage_1">GSF.Parsing.ISupportFrameImage`1</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The ConfigurationFrame1 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1__ctor">ConfigurationFrame1()</a></td><td>
Creates a new ConfigurationFrame1.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1__ctor_1">ConfigurationFrame1(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ConfigurationFrame1 from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1__ctor_2">ConfigurationFrame1(UInt32, UInt16, Ticks, UInt16)</a></td><td>
Creates a new ConfigurationFrame1 from specified parameters.</td></tr></table>&nbsp;
<a href="#configurationframe1-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can be queued for publication or should be processed immediately.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the ConfigurationFrame1 object.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_Attributes">ConfigurationFrameBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryImage">BinaryImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a></td><td>
Gets the binary body image of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_Cells">Cells</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationCellCollection">ConfigurationCellCollection</a> for this ConfigurationFrame1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_CommonHeader">CommonHeader</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader">CommonFrameHeader</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> was created.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_DraftRevision">DraftRevision</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> of this ConfigurationFrame1.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the ConfigurationFrame1 object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">ChannelBase.FooterImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_FooterLength">FooterLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_FooterImage">FooterImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">BinaryImageBase.FooterLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_FrameRate">FrameRate</a></td><td>
Gets or sets defined frame rate of this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_FrameType">FrameType</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> for this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the ConfigurationFrame1 object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">ChannelBase.HeaderImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_HeaderLength">HeaderLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_HeaderImage">HeaderImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">BinaryImageBase.HeaderLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_IDCode">IDCode</a></td><td>
Gets or sets the ID code of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_LastSortedMeasurement">LastSortedMeasurement</a></td><td>
Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Lifespan">Lifespan</a></td><td>
Gets the life-span of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> since its creation.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Measurements">Measurements</a></td><td>
Keyed measurements in this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets the parsed binary length derived from the parsing state, if any.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Published">Published</a></td><td>
Gets or sets published state of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_SortedMeasurements">SortedMeasurements</a></td><td>
Gets or sets total number of measurements that have been sorted into this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Source">Source</a></td><td>
Gets or sets the data source identifier for this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_State">State</a></td><td>
Gets or sets the parsing state for the this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_TicksPerFrame">TicksPerFrame</a></td><td>
Gets the defined <a href="T_GSF_Ticks">Ticks</a> per frame of this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_Timebase">Timebase</a></td><td>
Gets or sets the IEEE C37.118 resolution of fractional time stamps of this ConfigurationFrame1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_TimeQualityFlags">TimeQualityFlags</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_TimeQualityFlags">TimeQualityFlags</a> of this ConfigurationFrame1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a> of this ConfigurationFrame1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this ConfigurationFrame1.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Timestamp">ChannelFrameBase(T).Timestamp</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TimeTag">TimeTag</a></td><td>
Gets UNIX based time representation of the ticks of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_TypeID">TypeID</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> of this ConfigurationFrame1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated - this should normally be left as `true`.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_Version">Version</a></td><td>
Gets or sets the IEEE C37.118 protocol version of this ConfigurationFrame1.</td></tr></table>&nbsp;
<a href="#configurationframe1-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_AppendChecksum">AppendChecksum</a></td><td>
Appends checksum onto *buffer* starting at *startIndex*.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_CalculateChecksum">CalculateChecksum</a></td><td>
Calculates checksum of given *buffer*.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CalculateChecksum">ChannelFrameBase(T).CalculateChecksum(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ChecksumIsValid">ChecksumIsValid</a></td><td>
Determines if checksum in the *buffer* is valid.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CompareTo_1">CompareTo(Object)</a></td><td>
Compares the <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CompareTo">CompareTo(IFrame)</a></td><td>
Compares the <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> with an <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_Equals">Equals(IFrame)</a></td><td>
Determines whether the specified <a href="T_GSF_TimeSeries_IFrame">IFrame</a> is equal to the current <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateBodyImage">GenerateBodyImage</a></td><td>
Generates the binary body image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BodyLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateFooterImage">GenerateFooterImage</a></td><td>
Generates the binary footer image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateHeaderImage">GenerateHeaderImage</a></td><td>
Generates the binary header image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ConfigurationFrameBase_GetObjectData">ConfigurationFrameBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ParseBinaryImage">ParseBinaryImage</a></td><td>
Parses the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">BinaryImageBase.ParseFooterImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">BinaryImageBase.ParseHeaderImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationFrameBase_SetNominalFrequency">SetNominalFrequency</a></td><td>
Sets a new nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> for all <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> elements of each <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> in the <a href="P_GSF_PhasorProtocols_ConfigurationFrameBase_Cells">Cells</a> collection.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#configurationframe1-class">Back to Top</a>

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
<a href="#configurationframe1-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />