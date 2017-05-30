# ConfigurationCell Class
 

Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> that can be sent or received.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCellBase">GSF.PhasorProtocols.ChannelCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ConfigurationCellBase">GSF.PhasorProtocols.ConfigurationCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.IEEE1344.ConfigurationCell<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class ConfigurationCell : <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class ConfigurationCell
	Inherits <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class ConfigurationCell : public <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ConfigurationCell =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.ConfigurationCell = function();

Type.createClass(
	'GSF.PhasorProtocols.IEEE1344.ConfigurationCell',
	<a href="T_GSF_PhasorProtocols_ConfigurationCellBase">GSF.PhasorProtocols.ConfigurationCellBase</a>);
```

The ConfigurationCell type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell__ctor">ConfigurationCell(IConfigurationFrame)</a></td><td>
Creates a new ConfigurationCell.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell__ctor_2">ConfigurationCell(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ConfigurationCell from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell__ctor_1">ConfigurationCell(ConfigurationFrame, UInt64, LineFrequency)</a></td><td>
Creates a new ConfigurationCell from specified parameters.</td></tr></table>&nbsp;
<a href="#configurationcell-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_AnalogDataFormat">AnalogDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a> of this ConfigurationCell.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDataFormat">ConfigurationCellBase.AnalogDataFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_AnalogDefinitionCollection">AnalogDefinitionCollection</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the ConfigurationCell object.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_Attributes">ConfigurationCellBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_BodyImage">BodyImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_DataIsValid">DataIsValid</a></td><td>
Gets or sets flag that determines if data of this ConfigurationCell is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_DigitalDefinitions">DigitalDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_DigitalDefinitionCollection">DigitalDefinitionCollection</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the ConfigurationCell object.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FooterImage">ConfigurationCellBase.FooterImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_FooterLength">FooterLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_FooterImage">FooterImage</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FooterLength">ConfigurationCellBase.FooterLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrameRate">FrameRate</a></td><td>
Gets the specified frame rate of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_FrequencyDataFormat">FrequencyDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of the <a href="T_GSF_PhasorProtocols_IEEE1344_FrequencyDefinition">FrequencyDefinition</a> of this ConfigurationCell.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDataFormat">ConfigurationCellBase.FrequencyDataFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the ConfigurationCell object.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_HeaderImage">ConfigurationCellBase.HeaderImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_HeaderLength">HeaderLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_HeaderImage">HeaderImage</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_HeaderLength">ConfigurationCellBase.HeaderLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_IDCode">IDCode</a></td><td>
Gets or sets the ID code of this ConfigurationCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a></td><td>
Gets or sets the ID label of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabelImage">IDLabelImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabelLength">IDLabelLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_IDLabel">IDLabel</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_MaximumStationNameLength">MaximumStationNameLength</a></td><td>
Gets the maximum length of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_NominalFrequency">NominalFrequency</a></td><td>
Gets or sets the nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_Parent">Parent</a></td><td>
Gets a reference to the parent <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> for this ConfigurationCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorAngleFormat">PhasorAngleFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_PhasorCoordinateFormat">PhasorCoordinateFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this ConfigurationCell.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorCoordinateFormat">ConfigurationCellBase.PhasorCoordinateFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_PhasorDataFormat">PhasorDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this ConfigurationCell.
 (Overrides <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDataFormat">ConfigurationCellBase.PhasorDataFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a></td><td>
Gets a reference to the <a href="T_GSF_PhasorProtocols_PhasorDefinitionCollection">PhasorDefinitionCollection</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_RevisionCount">RevisionCount</a></td><td>
Gets or sets the revision count of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_State">State</a></td><td>
Gets or sets the parsing state for the this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a></td><td>
Gets or sets the station name of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationNameImage">StationNameImage</a></td><td>
Gets the binary image of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_StationName">StationName</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_StatusFlags">StatusFlags</a></td><td>
Gets or sets status flags of this ConfigurationCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_SynchronizationIsValid">SynchronizationIsValid</a></td><td>
Gets or sets flag that determines if timestamp of this ConfigurationCell is valid based on GPS lock.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_TriggerStatus">TriggerStatus</a></td><td>
Gets or sets trigger status of this ConfigurationCell.</td></tr></table>&nbsp;
<a href="#configurationcell-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_CompareTo_1">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_CompareTo">CompareTo(IConfigurationCell)</a></td><td>
Compares this instance to a specified <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> object and returns an indication of their relative values.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_Equals">Equals(IConfigurationCell)</a></td><td>
Returns a value indicating whether this instance is equal to specified <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> value.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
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
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ConfigurationCellBase_GetObjectData">ConfigurationCellBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Overrides <a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseFooterImage">ConfigurationCellBase.ParseFooterImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEEE1344_ConfigurationCell_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Overrides <a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ParseHeaderImage">ConfigurationCellBase.ParseHeaderImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationCellBase_ToString">ToString</a></td><td>
Gets the string representation of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.)</td></tr></table>&nbsp;
<a href="#configurationcell-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#configurationcell-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />