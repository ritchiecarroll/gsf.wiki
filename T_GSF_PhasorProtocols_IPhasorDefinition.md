# IPhasorDefinition Interface
 

Represents a protocol independent interface representation of a definition of a <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IPhasorDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>, 
	<a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**VB**<br />
``` VB
Public Interface IPhasorDefinition
	Inherits <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>), <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**C++**<br />
``` C++
public interface class IPhasorDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>, 
	<a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**F#**<br />
``` F#
type IPhasorDefinition =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IPhasorDefinition = function();
GSF.PhasorProtocols.IPhasorDefinition.createInterface('GSF.PhasorProtocols.IPhasorDefinition');
```

The IPhasorDefinition type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorDefinition_AngleFormat">AngleFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> of this IPhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_ConversionFactor">ConversionFactor</a></td><td>
Gets or sets the conversion factor of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorDefinition_CoordinateFormat">CoordinateFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> of this IPhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_Index">Index</a></td><td>
Gets or sets the index of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_Label">Label</a></td><td>
Gets or sets the label of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_LabelImage">LabelImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_IChannelDefinition_Label">Label</a> of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_MaximumLabelLength">MaximumLabelLength</a></td><td>
Gets the maximum length of the <a href="P_GSF_PhasorProtocols_IChannelDefinition_Label">Label</a> of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_MaximumScalingValue">MaximumScalingValue</a></td><td>
Gets the maximum value for the <a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_Offset">Offset</a></td><td>
Gets or sets the offset of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_Parent">Parent</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorDefinition_PhasorType">PhasorType</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_IPhasorDefinition_PhasorType">PhasorType</a> of this IPhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalePerBit">ScalePerBit</a></td><td>
Gets the scale/bit value of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalingValue">ScalingValue</a></td><td>
Gets or sets the integer scaling value of this <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannel_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IPhasorDefinition_VoltageReference">VoltageReference</a></td><td>
Gets or sets the associated IPhasorDefinition that represents the voltage reference (if any).</td></tr></table>&nbsp;
<a href="#iphasordefinition-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo(T)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">Equals</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#iphasordefinition-interface">Back to Top</a>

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
<a href="#iphasordefinition-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />