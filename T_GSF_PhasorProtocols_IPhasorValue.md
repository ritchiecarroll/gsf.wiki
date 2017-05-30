# IPhasorValue Interface
 

Represents a protocol independent interface representation of a phasor value.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IPhasorValue : <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>, 
	<a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
Public Interface IPhasorValue
	Inherits <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>), <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
public interface class IPhasorValue : <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>, 
	<a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
type IPhasorValue =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IPhasorValue = function();
GSF.PhasorProtocols.IPhasorValue.createInterface('GSF.PhasorProtocols.IPhasorValue');
```

The IPhasorValue type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Angle">Angle</a></td><td>
Gets or sets the <a href="T_GSF_Units_Angle">Angle</a> value (a.k.a., the argument) of this IPhasorValue, in radians.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_AngleFormat">AngleFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_CompositeValueCount">CompositeValueCount</a></td><td>
Gets total number of composite values that this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> provides.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_CoordinateFormat">CoordinateFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> typically derived from <a href="P_GSF_PhasorProtocols_IChannelDefinition_DataFormat">DataFormat</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Definition">Definition</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Imaginary">Imaginary</a></td><td>
Gets or sets the imaginary floating point value of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_IsEmpty">IsEmpty</a></td><td>
Gets boolean value that determines if none of the composite values of <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> have been assigned a value.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Label">Label</a></td><td>
Gets text based label of this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> typically derived from <a href="P_GSF_PhasorProtocols_IChannelDefinition_Label">Label</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Magnitude">Magnitude</a></td><td>
Gets or sets the magnitude value (a.k.a., the absolute value or modulus) of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Measurements">Measurements</a></td><td>
Gets the composite values of this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> as an array of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelValue_1_Parent">Parent</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Phasor">Phasor</a></td><td>
Gets <a href="T_GSF_Units_EE_Phasor">Phasor</a> value from this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Real">Real</a></td><td>
Gets or sets the real floating point value of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_Type">Type</a></td><td>
Gets the <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_UnscaledImaginary">UnscaledImaginary</a></td><td>
Gets or sets the unscaled integer representation of the imaginary value of this IPhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorValue_UnscaledReal">UnscaledReal</a></td><td>
Gets or sets the unscaled integer representation of the real value of this IPhasorValue.</td></tr></table>&nbsp;
<a href="#iphasorvalue-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IChannelValue_1_GetCompositeValue">GetCompositeValue</a></td><td>
Gets the specified composite value of this <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#iphasorvalue-interface">Back to Top</a>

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
<a href="#iphasorvalue-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />