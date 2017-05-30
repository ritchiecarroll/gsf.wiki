# PhasorValueBase Class
 

Represents the common implementation of the protocol independent representation of a phasor value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">GSF.PhasorProtocols.ChannelValueBase</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.PhasorValueBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy">More...</a>
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public abstract class PhasorValueBase : <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>, 
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public MustInherit Class PhasorValueBase
	Inherits <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)
	Implements <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>), 
	<a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class PhasorValueBase abstract : public <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>, 
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type PhasorValueBase =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>
        interface <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>>
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.PhasorValueBase = function();

Type.createClass(
	'GSF.PhasorProtocols.PhasorValueBase',
	<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">GSF.PhasorProtocols.ChannelValueBase`1</a>,
	<a href="T_GSF_PhasorProtocols_IPhasorValue">GSF.PhasorProtocols.IPhasorValue</a>,
	<a href="T_GSF_PhasorProtocols_IChannelValue_1">GSF.PhasorProtocols.IChannelValue`1</a>,
	<a href="T_GSF_PhasorProtocols_IChannel">GSF.PhasorProtocols.IChannel</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>);
```

The PhasorValueBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase__ctor_3">PhasorValueBase(SerializationInfo, StreamingContext)</a></td><td>
Creates a new PhasorValueBase from serialization parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase__ctor">PhasorValueBase(IDataCell, IPhasorDefinition)</a></td><td>
Creates a new PhasorValueBase.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase__ctor_1">PhasorValueBase(IDataCell, IPhasorDefinition, Angle, Double)</a></td><td>
Creates a new PhasorValueBase from specified parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase__ctor_2">PhasorValueBase(IDataCell, IPhasorDefinition, Double, Double)</a></td><td>
Creates a new PhasorValueBase from specified parameters.</td></tr></table>&nbsp;
<a href="#phasorvaluebase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Angle">Angle</a></td><td>
Gets or sets the <a href="T_GSF_Units_Angle">Angle</a> value (a.k.a., the argument) of this PhasorValueBase, in radians.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_AngleFormat">AngleFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this PhasorValueBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Attributes">ChannelValueBase(T).Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the PhasorValueBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_BodyImage">ChannelBase.BodyImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_PhasorValueBase_BodyImage">BodyImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BinaryImageBase.BodyLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_CompositeValueCount">CompositeValueCount</a></td><td>
Gets total number of composite values that this PhasorValueBase provides.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelValueBase_1_CompositeValueCount">ChannelValueBase(T).CompositeValueCount</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_CoordinateFormat">CoordinateFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Definition">Definition</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a></td><td>
Gets the length of the footer portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Imaginary">Imaginary</a></td><td>
Gets or sets the imaginary value of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_IsEmpty">IsEmpty</a></td><td>
Gets boolean value that determines if none of the composite values of PhasorValueBase have been assigned a value.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelValueBase_1_IsEmpty">ChannelValueBase(T).IsEmpty</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Label">Label</a></td><td>
Gets text based label of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Magnitude">Magnitude</a></td><td>
Gets or sets the magnitude value (a.k.a., the absolute value or modulus) of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Measurements">Measurements</a></td><td>
Gets the composite values of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a> as an array of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Parent">Parent</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Phasor">Phasor</a></td><td>
Gets <a href="T_GSF_Units_EE_Phasor">Phasor</a> value from this <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Real">Real</a></td><td>
Gets or sets the real value of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Type">Type</a></td><td>
Gets the <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_UnscaledImaginary">UnscaledImaginary</a></td><td>
Gets or sets the unscaled integer representation of the imaginary value of this PhasorValueBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_UnscaledReal">UnscaledReal</a></td><td>
Gets or sets the unscaled integer representation of the real value of this PhasorValueBase.</td></tr></table>&nbsp;
<a href="#phasorvaluebase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_CalculatePower">CalculatePower</a></td><td>
Calculates watts from imaginary and real components of a voltage and current phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_CalculateVars">CalculateVars</a></td><td>
Calculates vars (total volt-amperes of reactive power) from imaginary and real components of a voltage and current phasor.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_CreateMeasurement">CreateMeasurement</a></td><td>
Creates a new <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value for specified composite value for this PhasorValueBase.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelValueBase_1_CreateMeasurement">ChannelValueBase(T).CreateMeasurement(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateBodyImage">GenerateBodyImage</a></td><td>
Generates the binary body image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BodyLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateFooterImage">GenerateFooterImage</a></td><td>
Generates the binary footer image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateHeaderImage">GenerateHeaderImage</a></td><td>
Generates the binary header image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_GetCompositeValue">GetCompositeValue</a></td><td>
Gets the specified composite value of this PhasorValueBase.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelValueBase_1_GetCompositeValue">ChannelValueBase(T).GetCompositeValue(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelValueBase_1_GetObjectData">ChannelValueBase(T).GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseBodyImage">BinaryImageBase.ParseBodyImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#phasorvaluebase-class">Back to Top</a>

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
<a href="#phasorvaluebase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">GSF.PhasorProtocols.ChannelValueBase</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.PhasorValueBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">GSF.PhasorProtocols.BPAPDCstream.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_FNET_PhasorValue">GSF.PhasorProtocols.FNET.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEC61850_90_5_PhasorValue">GSF.PhasorProtocols.IEC61850_90_5.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEE1344_PhasorValue">GSF.PhasorProtocols.IEEE1344.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_PhasorValue">GSF.PhasorProtocols.IEEEC37_118.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Macrodyne_PhasorValue">GSF.PhasorProtocols.Macrodyne.PhasorValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">GSF.PhasorProtocols.SelFastMessage.PhasorValue</a><br />