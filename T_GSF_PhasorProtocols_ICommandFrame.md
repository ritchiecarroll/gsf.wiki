# ICommandFrame Interface
 

Represents a protocol independent interface representation of any kind of command frame that contains a collection of <a href="T_GSF_PhasorProtocols_ICommandCell">ICommandCell</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ICommandFrame : <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><<a href="T_GSF_PhasorProtocols_ICommandCell">ICommandCell</a>>, 
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
Public Interface ICommandFrame
	Inherits <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a>(Of <a href="T_GSF_PhasorProtocols_ICommandCell">ICommandCell</a>), <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
public interface class ICommandFrame : <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><<a href="T_GSF_PhasorProtocols_ICommandCell">ICommandCell</a>^>, 
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
type ICommandFrame =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelFrame_1">IChannelFrame</a><<a href="T_GSF_PhasorProtocols_ICommandCell">ICommandCell</a>>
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
GSF.PhasorProtocols.ICommandFrame = function();
GSF.PhasorProtocols.ICommandFrame.createInterface('GSF.PhasorProtocols.ICommandFrame');
```

The ICommandFrame type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ICommandFrame_Cells">Cells</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_CommandCellCollection">CommandCellCollection</a> for this ICommandFrame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ICommandFrame_Command">Command</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> for this ICommandFrame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_TimeSeries_IFrame">IFrame</a> was created.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ICommandFrame_ExtendedData">ExtendedData</a></td><td>
Gets or sets extended binary image data for this ICommandFrame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrame_FrameType">FrameType</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> for this <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrame_IDCode">IDCode</a></td><td>
Gets or sets the ID code of this <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_LastSortedMeasurement">LastSortedMeasurement</a></td><td>
Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_Lifespan">Lifespan</a></td><td>
Gets the life-span of this <a href="T_GSF_TimeSeries_IFrame">IFrame</a> since its creation.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_Measurements">Measurements</a></td><td>
Keyed measurements in this <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_Published">Published</a></td><td>
Gets or sets published state of this <a href="T_GSF_TimeSeries_IFrame">IFrame</a> (pre-processing).
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_SortedMeasurements">SortedMeasurements</a></td><td>
Gets or sets total number of measurements that have been sorted into this <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ICommandFrame_State">State</a></td><td>
Gets or sets the parsing state for the this ICommandFrame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IFrame_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented in this <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrame_TimeTag">TimeTag</a></td><td>
Gets UNIX based time representation of the ticks of this <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.)</td></tr></table>&nbsp;
<a href="#icommandframe-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo(T)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(<a href="T_GSF_TimeSeries_IFrame">IFrame</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">Equals</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(<a href="T_GSF_TimeSeries_IFrame">IFrame</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#icommandframe-interface">Back to Top</a>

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
<a href="#icommandframe-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />