# PhasorDefinition Class
 

Represents the BPA PDCstream implementation of a <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">GSF.PhasorProtocols.ChannelDefinitionBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">GSF.PhasorProtocols.PhasorDefinitionBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.BPAPDCstream.PhasorDefinition<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class PhasorDefinition : <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class PhasorDefinition
	Inherits <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class PhasorDefinition : public <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type PhasorDefinition =  
    class
        inherit <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.PhasorDefinition = function();

Type.createClass(
	'GSF.PhasorProtocols.BPAPDCstream.PhasorDefinition',
	<a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">GSF.PhasorProtocols.PhasorDefinitionBase</a>);
```

The PhasorDefinition type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition__ctor_2">PhasorDefinition(IConfigurationCell)</a></td><td>
Creates a new PhasorDefinition from specified parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition__ctor_3">PhasorDefinition(SerializationInfo, StreamingContext)</a></td><td>
Creates a new PhasorDefinition from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition__ctor">PhasorDefinition(ConfigurationCell, Int32, String)</a></td><td>
Creates a new PhasorDefinition from specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition__ctor_1">PhasorDefinition(ConfigurationCell, String, UInt32, Double, PhasorType, PhasorDefinition)</a></td><td>
Creates a new PhasorDefinition from specified parameters.</td></tr></table>&nbsp;
<a href="#phasordefinition-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_AngleFormat">AngleFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this PhasorDefinition object.
 (Overrides <a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_Attributes">PhasorDefinitionBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_BodyImage">BodyImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_CalFactor">CalFactor</a></td><td>
Gets or sets calibration factor of this PhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_ConversionFactor">ConversionFactor</a></td><td>
Gets or sets the conversion factor of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ConversionFactor">ChannelDefinitionBase.ConversionFactor</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_CoordinateFormat">CoordinateFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_DataFormat">DataFormat</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a></td><td>
Gets the length of the footer portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Index">Index</a></td><td>
Gets or sets the index of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Label">Label</a></td><td>
Gets or sets the label of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_LabelImage">LabelImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Label">Label</a> of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_MaximumLabelLength">MaximumLabelLength</a></td><td>
Gets the maximum length of the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Label">Label</a> of this PhasorDefinition.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_MaximumLabelLength">ChannelDefinitionBase.MaximumLabelLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_MaximumScalingValue">MaximumScalingValue</a></td><td>
Gets the maximum value for the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Offset">Offset</a></td><td>
Gets or sets the offset of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_Parent">Parent</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> parent of this PhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_PhasorType">PhasorType</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_PhasorType">PhasorType</a> of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_Ratio">Ratio</a></td><td>
Gets or sets ratio of this PhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalePerBit">ScalePerBit</a></td><td>
Gets the scale/bit for the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalingValue">ScalingValue</a></td><td>
Gets or sets the integer scaling value of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_Shunt">Shunt</a></td><td>
Gets or sets shunt value of this PhasorDefinition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_VoltageReference">VoltageReference</a></td><td>
Gets or sets the associated <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> that represents the voltage reference (if any).
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_VoltageReferenceIndex">VoltageReferenceIndex</a></td><td>
Gets or sets voltage reference index of this PhasorDefinition.</td></tr></table>&nbsp;
<a href="#phasordefinition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_CompareTo_1">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_CompareTo">CompareTo(IChannelDefinition)</a></td><td>
Compares this instance to a specified <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> object and returns an indication of their relative values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_Equals">Equals(IChannelDefinition)</a></td><td>
Returns a value indicating whether this instance is equal to specified <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> value.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateBodyImage">GenerateBodyImage</a></td><td>
Generates the binary body image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BodyLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateFooterImage">GenerateFooterImage</a></td><td>
Generates the binary footer image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateHeaderImage">GenerateHeaderImage</a></td><td>
Generates the binary header image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_PhasorDefinitionBase_GetObjectData">PhasorDefinitionBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelDefinitionBase_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_PhasorDefinitionBase_ToString">ToString</a></td><td>
Gets the string representation of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.)</td></tr></table>&nbsp;
<a href="#phasordefinition-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#phasordefinition-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />