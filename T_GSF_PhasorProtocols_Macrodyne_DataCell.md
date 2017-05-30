# DataCell Class
 

Represents the Macrodyne implementation of a <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> that can be sent or received.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageBase">GSF.Parsing.BinaryImageBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelBase">GSF.PhasorProtocols.ChannelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCellBase">GSF.PhasorProtocols.ChannelCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_DataCellBase">GSF.PhasorProtocols.DataCellBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.Macrodyne.DataCell<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class DataCell : <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class DataCell
	Inherits <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class DataCell : public <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type DataCell =  
    class
        inherit <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.DataCell = function();

Type.createClass(
	'GSF.PhasorProtocols.Macrodyne.DataCell',
	<a href="T_GSF_PhasorProtocols_DataCellBase">GSF.PhasorProtocols.DataCellBase</a>);
```

The DataCell type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_DataCell__ctor_2">DataCell(SerializationInfo, StreamingContext)</a></td><td>
Creates a new DataCell from serialization parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_DataCell__ctor">DataCell(IDataFrame, IConfigurationCell)</a></td><td>
Creates a new DataCell.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_DataCell__ctor_1">DataCell(DataFrame, ConfigurationCell, Boolean)</a></td><td>
Creates a new DataCell from specified parameters.</td></tr></table>&nbsp;
<a href="#datacell-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_AllValuesAssigned">AllValuesAssigned</a></td><td>
Gets flag that determines if all values of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a> have been assigned.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_AnalogValues">AnalogValues</a></td><td>
Gets <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a> of this DataCell.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_AnalogValues">DataCellBase.AnalogValues</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the DataCell object.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_Attributes">DataCellBase.Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_BodyImage">BodyImage</a></td><td>
Gets the binary body image of the <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_DataCellBase_BodyImage">BodyImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_ClockStatusFlags">ClockStatusFlags</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_Macrodyne_ClockStatusFlags">ClockStatusFlags</a> for this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_CommonStatusFlags">CommonStatusFlags</a></td><td>
Gets or sets common status flags of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_ConfigurationCell">ConfigurationCell</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_ConfigurationCell">ConfigurationCell</a> associated with this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_DataIsValid">DataIsValid</a></td><td>
Gets or sets flag that determines if data of this DataCell is valid.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_DataIsValid">DataCellBase.DataIsValid</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_DataSortingType">DataSortingType</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> of this DataCell.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_DataSortingType">DataCellBase.DataSortingType</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_DeviceError">DeviceError</a></td><td>
Gets or sets flag that determines if source device of this DataCell is reporting an error.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_DeviceError">DataCellBase.DeviceError</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_DigitalValues">DigitalValues</a></td><td>
Gets <a href="T_GSF_PhasorProtocols_DigitalValueCollection">DigitalValueCollection</a>of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_FooterLength">FooterLength</a></td><td>
Gets the length of the footer portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_FrequencyValue">FrequencyValue</a></td><td>
Gets <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a> of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_GpsStatus">GpsStatus</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_Macrodyne_GpsStatus">GpsStatus</a> for this DataCell.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_IDCode">IDCode</a></td><td>
Gets the numeric ID code for this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_IDLabel">IDLabel</a></td><td>
Gets ID label of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_Parent">Parent</a></td><td>
Gets or sets the reference to parent <a href="T_GSF_PhasorProtocols_Macrodyne_DataFrame">DataFrame</a> of this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_PhasorValues">PhasorValues</a></td><td>
Gets <a href="T_GSF_PhasorProtocols_PhasorValueCollection">PhasorValueCollection</a> of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_ReferencePhasor">ReferencePhasor</a></td><td>
Gets or sets reference phasor value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_ReferenceSampleNumber">ReferenceSampleNumber</a></td><td>
Gets or sets reference phasor sample number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_State">State</a></td><td>
Gets or sets the parsing state for the this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_StationName">StationName</a></td><td>
Gets station name of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_Status1Flags">Status1Flags</a></td><td>
Gets or sets status 1 flags for this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_Status2Flags">Status2Flags</a></td><td>
Gets or sets status 2 flags for this DataCell.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellBase_StatusFlags">StatusFlags</a></td><td>
Gets or sets 16-bit status flags of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_SynchronizationIsValid">SynchronizationIsValid</a></td><td>
Gets or sets flag that determines if timestamp of this DataCell is valid based on GPS lock.
 (Overrides <a href="P_GSF_PhasorProtocols_DataCellBase_SynchronizationIsValid">DataCellBase.SynchronizationIsValid</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_DataCell_TriggerReason">TriggerReason</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_Macrodyne_TriggerReason">TriggerReason</a> for this DataCell.</td></tr></table>&nbsp;
<a href="#datacell-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_DataCell_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_DataCellBase_GetObjectData">DataCellBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_DataCell_ParseBodyImage">ParseBodyImage</a></td><td>
Parses the binary body image.
 (Overrides <a href="M_GSF_PhasorProtocols_DataCellBase_ParseBodyImage">DataCellBase.ParseBodyImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseFooterImage">ParseFooterImage</a></td><td>
Parses the binary footer image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageBase_ParseHeaderImage">ParseHeaderImage</a></td><td>
Parses the binary header image.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelCellBase_ToString">ToString</a></td><td>
Gets the string representation of this <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.)</td></tr></table>&nbsp;
<a href="#datacell-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datacell-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />