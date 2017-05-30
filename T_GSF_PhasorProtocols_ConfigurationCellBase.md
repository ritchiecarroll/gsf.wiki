# ConfigurationCellBase Class
 

Represents the protocol independent common implementation of all configuration elements for cells in a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCellBase">GSF.PhasorProtocols.ChannelCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.ConfigurationCellBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy">More...</a>
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public abstract class ConfigurationCellBase : <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>, 
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>, <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public MustInherit Class ConfigurationCellBase
	Inherits <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>
	Implements <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>, <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class ConfigurationCellBase abstract : public <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>, 
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>, <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>, <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ConfigurationCellBase =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>
        interface <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>
        interface <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationCellBase = function();

Type.createClass(
	'GSF.PhasorProtocols.ConfigurationCellBase',
	<a href="T_GSF_PhasorProtocols_ChannelCellBase">GSF.PhasorProtocols.ChannelCellBase</a>,
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a>,
	<a href="T_GSF_PhasorProtocols_IChannelCell">GSF.PhasorProtocols.IChannelCell</a>,
	<a href="T_GSF_PhasorProtocols_IChannel">GSF.PhasorProtocols.IChannel</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>);
```

The ConfigurationCellBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase__ctor_1">ConfigurationCellBase(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ConfigurationCellBase from serialization parameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase__ctor">ConfigurationCellBase(IConfigurationFrame, UInt16, Int32, Int32, Int32)</a></td><td>
Creates a new ConfigurationCellBase from specified parameters.</td></tr></table>&nbsp;
<a href="#configurationcellbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDataFormat">AnalogDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_AnalogDefinitionCollection">AnalogDefinitionCollection</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the ConfigurationCellBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelCellBase_Attributes">ChannelCellBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the ConfigurationCellBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_BodyImage">ChannelBase.BodyImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyImage">BodyImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BinaryImageBase.BodyLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_DigitalDefinitions">DigitalDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_DigitalDefinitionCollection">DigitalDefinitionCollection</a> of this ConfigurationCellBase.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the ConfigurationCellBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">ChannelBase.FooterImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FooterLength">FooterLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FooterImage">FooterImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">BinaryImageBase.FooterLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrameRate">FrameRate</a></td><td>
Gets the specified frame rate of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDataFormat">FrequencyDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> of this ConfigurationCellBase.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the ConfigurationCellBase object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">ChannelBase.HeaderImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_HeaderImage">HeaderImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">BinaryImageBase.HeaderLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCellBase_IDCode">IDCode</a></td><td>
Gets or sets the numeric ID code for this <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a></td><td>
Gets or sets the ID label of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabelImage">IDLabelImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabelLength">IDLabelLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_MaximumStationNameLength">MaximumStationNameLength</a></td><td>
Gets the maximum length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_NominalFrequency">NominalFrequency</a></td><td>
Gets or sets the nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_Parent">Parent</a></td><td>
Gets or sets a reference to the parent <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> for this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorAngleFormat">PhasorAngleFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorCoordinateFormat">PhasorCoordinateFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDataFormat">PhasorDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_PhasorDefinitionCollection">PhasorDefinitionCollection</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_RevisionCount">RevisionCount</a></td><td>
Gets or sets the revision count of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_State">State</a></td><td>
Gets or sets the parsing state for the this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a></td><td>
Gets or sets the station name of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationNameImage">StationNameImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a> of this ConfigurationCellBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr></table>&nbsp;
<a href="#configurationcellbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_CompareTo_1">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_CompareTo">CompareTo(IConfigurationCell)</a></td><td>
Compares this instance to a specified <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_Equals">Equals(IConfigurationCell)</a></td><td>
Returns a value indicating whether this instance is equal to specified <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> value.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelBase_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateBodyImage">GenerateBodyImage</a></td><td>
Generates the binary body image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_BodyLength">BodyLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateFooterImage">GenerateFooterImage</a></td><td>
Generates the binary footer image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_GenerateHeaderImage">GenerateHeaderImage</a></td><td>
Generates the binary header image and copies it into the given buffer, for <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCellBase_GetObjectData">ChannelCellBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseBodyImage">BinaryImageBase.ParseBodyImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">BinaryImageBase.ParseFooterImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Overrides <a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">BinaryImageBase.ParseHeaderImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ToString">ToString</a></td><td>
Gets the string representation of this ConfigurationCellBase.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCellBase_ToString">ChannelCellBase.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#configurationcellbase-class">Back to Top</a>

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
<a href="#configurationcellbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCellBase">GSF.PhasorProtocols.ChannelCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.ConfigurationCellBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">GSF.PhasorProtocols.Anonymous.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">GSF.PhasorProtocols.BPAPDCstream.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_FNET_ConfigurationCell">GSF.PhasorProtocols.FNET.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">GSF.PhasorProtocols.IEC61850_90_5.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">GSF.PhasorProtocols.IEEE1344.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationCell">GSF.PhasorProtocols.IEEEC37_118.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">GSF.PhasorProtocols.Macrodyne.ConfigurationCell</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">GSF.PhasorProtocols.SelFastMessage.ConfigurationCell</a><br />