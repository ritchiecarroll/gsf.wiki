# PhasorValue Class
 

Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">GSF.PhasorProtocols.ChannelValueBase</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_PhasorValueBase">GSF.PhasorProtocols.PhasorValueBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.SelFastMessage.PhasorValue<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class PhasorValue : <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class PhasorValue
	Inherits <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class PhasorValue : public <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type PhasorValue =  
    class
        inherit <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.PhasorValue = function();

Type.createClass(
	'GSF.PhasorProtocols.SelFastMessage.PhasorValue',
	<a href="T_GSF_PhasorProtocols_PhasorValueBase">GSF.PhasorProtocols.PhasorValueBase</a>);
```

The PhasorValue type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_PhasorValue__ctor_3">PhasorValue(SerializationInfo, StreamingContext)</a></td><td>
Creates a new PhasorValue from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_PhasorValue__ctor">PhasorValue(IDataCell, IPhasorDefinition)</a></td><td>
Creates a new PhasorValue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_PhasorValue__ctor_1">PhasorValue(DataCell, PhasorDefinition, Angle, Double)</a></td><td>
Creates a new PhasorValue from specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_PhasorValue__ctor_2">PhasorValue(DataCell, PhasorDefinition, Double, Double)</a></td><td>
Creates a new PhasorValue from specified parameters.</td></tr></table>&nbsp;
<a href="#phasorvalue-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Angle">Angle</a></td><td>
Gets or sets the <a href="T_GSF_Units_Angle">Angle</a> value (a.k.a., the argument) of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>, in radians.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_AngleFormat">AngleFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_PhasorValue_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a> object.
 (Overrides <a href="P_GSF_PhasorProtocols_PhasorValueBase_BodyImage">PhasorValueBase.BodyImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_PhasorValue_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_SelFastMessage_PhasorValue_BodyImage">BodyImage</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_PhasorValueBase_BodyLength">PhasorValueBase.BodyLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_CompositeValueCount">CompositeValueCount</a></td><td>
Gets total number of composite values that this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a> provides.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_CoordinateFormat">CoordinateFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_PhasorValue_Definition">Definition</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a> associated with this PhasorValue.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a></td><td>
Gets the length of the footer portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Imaginary">Imaginary</a></td><td>
Gets or sets the imaginary value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_IsEmpty">IsEmpty</a></td><td>
Gets boolean value that determines if none of the composite values of <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a> have been assigned a value.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Label">Label</a></td><td>
Gets text based label of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Magnitude">Magnitude</a></td><td>
Gets or sets the magnitude value (a.k.a., the absolute value or modulus) of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueBase_1_Measurements">Measurements</a></td><td>
Gets the composite values of this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a> as an array of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_SelFastMessage_PhasorValue_Parent">Parent</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> parent of this PhasorValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Phasor">Phasor</a></td><td>
Gets <a href="T_GSF_Units_EE_Phasor">Phasor</a> value from this <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Real">Real</a></td><td>
Gets or sets the real value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_Type">Type</a></td><td>
Gets the <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_UnscaledImaginary">UnscaledImaginary</a></td><td>
Gets or sets the unscaled integer representation of the imaginary value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorValueBase_UnscaledReal">UnscaledReal</a></td><td>
Gets or sets the unscaled integer representation of the real value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr></table>&nbsp;
<a href="#phasorvalue-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_CreateMeasurement">CreateMeasurement</a></td><td>
Creates a new <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value for specified composite value for this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
Gets the specified composite value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_PhasorValueBase_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_SelFastMessage_PhasorValue_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Overrides <a href="M_GSF_PhasorProtocols_PhasorValueBase_ParseBodyImage">PhasorValueBase.ParseBodyImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#phasorvalue-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#phasorvalue-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />