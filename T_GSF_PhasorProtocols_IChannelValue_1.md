# IChannelValue(*T*) Interface
 

Represents a protocol independent interface representation any kind of <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> data value.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IChannelValue<T> : <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
where T : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>

```

**VB**<br />
``` VB
Public Interface IChannelValue(Of T As <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>)
	Inherits <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
public interface class IChannelValue : <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
type IChannelValue<'T when 'T : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>> =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> type that represents the IChannelValue(T) definition.</dd></dl>&nbsp;
The IChannelValue(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_CompositeValueCount">CompositeValueCount</a></td><td>
Gets total number of composite values that this IChannelValue(T) provides.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this IChannelValue(T) typically derived from <a href="P_GSF_PhasorProtocols_IChannelDefinition_DataFormat">DataFormat</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Definition">Definition</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> associated with this IChannelValue(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_IsEmpty">IsEmpty</a></td><td>
Gets boolean value that determines if none of the composite values of IChannelValue(T) have been assigned a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Label">Label</a></td><td>
Gets text based label of this IChannelValue(T) typically derived from <a href="P_GSF_PhasorProtocols_IChannelDefinition_Label">Label</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Measurements">Measurements</a></td><td>
Gets the composite values of this IChannelValue(T) as an array of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Parent">Parent</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this IChannelValue(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr></table>&nbsp;
<a href="#ichannelvalue(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IChannelValue_1_GetCompositeValue">GetCompositeValue</a></td><td>
Gets the specified composite value of this IChannelValue(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#ichannelvalue(*t*)-interface">Back to Top</a>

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
<a href="#ichannelvalue(*t*)-interface">Back to Top</a>

## Remarks
Each instance of IChannelValue(T) will have a more specific derived implementation (e.g., <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a> and <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>), these specific implementations of IChannelValue(T) will be referenced children of a <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>.<br /> The IChannelValue(T) uses the specified <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> type to define its properties.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />