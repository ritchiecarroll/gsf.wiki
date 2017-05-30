# ChannelFrameBase(*T*) Class
 

Represents the protocol independent common implementation of any frame of data that can be sent or received.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.ChannelFrameBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_CommandFrameBase">GSF.PhasorProtocols.CommandFrameBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">GSF.PhasorProtocols.ConfigurationFrameBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_DataFrameBase">GSF.PhasorProtocols.DataFrameBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_HeaderFrameBase">GSF.PhasorProtocols.HeaderFrameBase</a><br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public abstract class ChannelFrameBase<T> : <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><T>, <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public MustInherit Class ChannelFrameBase(Of T As <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>)
	Inherits <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>
	Implements <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a>(Of T), <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
generic<typename T>
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>
public ref class ChannelFrameBase abstract : public <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><T>, <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ChannelFrameBase<'T when 'T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>> =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><'T>
        interface <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="T_GSF_TimeSeries_IFrame">IFrame</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> type that the ChannelFrameBase(T) contains.</dd></dl>&nbsp;
The ChannelFrameBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1__ctor">ChannelFrameBase(T)(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ChannelFrameBase(T) from serialization parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1__ctor_1">ChannelFrameBase(T)(UInt16, IChannelCellCollection(T), Ticks)</a></td><td>
Creates a new ChannelFrameBase(T) from specified parameters.</td></tr></table>&nbsp;
<a href="#channelframebase(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can be queued for publication or should be processed immediately.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the ChannelFrameBase(T) object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_Attributes">ChannelBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of this ChannelFrameBase(T).
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">ChannelBase.BinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryImage">BinaryImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryImageBase.BinaryLength</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a></td><td>
Gets the binary body image of this ChannelFrameBase(T).
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_BodyImage">ChannelBase.BodyImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BinaryImageBase.BodyLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Cells">Cells</a></td><td>
Gets the strongly-typed reference to the collection of cells for this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this ChannelFrameBase(T) was created.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a></td><td>
Gets the length of the footer portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_FrameType">FrameType</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> for this ChannelFrameBase(T).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_IDCode">IDCode</a></td><td>
Gets or sets the ID code of this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_LastSortedMeasurement">LastSortedMeasurement</a></td><td>
Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Lifespan">Lifespan</a></td><td>
Gets the life-span of this ChannelFrameBase(T) since its creation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Measurements">Measurements</a></td><td>
Keyed measurements in this ChannelFrameBase(T).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets the parsed binary length derived from the parsing state, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Published">Published</a></td><td>
Gets or sets published state of this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_SortedMeasurements">SortedMeasurements</a></td><td>
Gets or sets total number of measurements that have been sorted into this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Source">Source</a></td><td>
Gets or sets the data source identifier for this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_State">State</a></td><td>
Gets or sets the parsing state for the this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TimeTag">TimeTag</a></td><td>
Gets UNIX based time representation of the ticks of this ChannelFrameBase(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated - this should normally be left as `true`.</td></tr></table>&nbsp;
<a href="#channelframebase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_AppendChecksum">AppendChecksum</a></td><td>
Appends checksum onto *buffer* starting at *startIndex*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CalculateChecksum">CalculateChecksum</a></td><td>
Calculates checksum of given *buffer*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ChecksumIsValid">ChecksumIsValid</a></td><td>
Determines if checksum in the *buffer* is valid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CompareTo_1">CompareTo(Object)</a></td><td>
Compares the ChannelFrameBase(T) with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_CompareTo">CompareTo(IFrame)</a></td><td>
Compares the ChannelFrameBase(T) with an <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current ChannelFrameBase(T).
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_Equals">Equals(IFrame)</a></td><td>
Determines whether the specified <a href="T_GSF_TimeSeries_IFrame">IFrame</a> is equal to the current ChannelFrameBase(T).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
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
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ParseBinaryImage">ParseBinaryImage</a></td><td>
Parses the binary image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">BinaryImageBase.ParseBinaryImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelFrameBase_1_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseBodyImage">BinaryImageBase.ParseBodyImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#channelframebase(*t*)-class">Back to Top</a>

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
<a href="#channelframebase(*t*)-class">Back to Top</a>

## Remarks

This phasor protocol implementation defines a "frame" as a collection of cells (logical units of data). For example, a <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a> could be defined as a PMU within a frame of data, a <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a> (derived from ChannelFrameBase(T)), that contains multiple PMU's coming from a PDC.

This class implements the <a href="T_GSF_TimeSeries_IFrame">IFrame</a> interface so it can be cooperatively integrated into measurement concentration. For more information see the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> class.


## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />