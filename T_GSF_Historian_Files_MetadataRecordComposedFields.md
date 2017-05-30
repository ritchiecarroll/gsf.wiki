# MetadataRecordComposedFields Class
 

Defines specific fields for <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>s that are of type <a href="T_GSF_Historian_Files_DataType">Composed</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.MetadataRecordComposedFields<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MetadataRecordComposedFields : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Class MetadataRecordComposedFields
	Implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class MetadataRecordComposedFields : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type MetadataRecordComposedFields =  
    class
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataRecordComposedFields = function();

Type.createClass(
	'GSF.Historian.Files.MetadataRecordComposedFields',
	null,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The MetadataRecordComposedFields type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_BinaryLength">BinaryLength</a></td><td>
Gets the length of the MetadataRecordComposedFields.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_CompressionLimit">CompressionLimit</a></td><td>
Gets or sets the amount, expressed in <a href="P_GSF_Historian_Files_MetadataRecordComposedFields_EngineeringUnits">EngineeringUnits</a>, by which data values for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> must changed before being archived.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_DisplayDigits">DisplayDigits</a></td><td>
Gets or sets the number of digits after the decimal point to be displayed for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_EngineeringUnits">EngineeringUnits</a></td><td>
Gets or sets the engineering units of archived data values for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_Equation">Equation</a></td><td>
Gets or sets the mathematical equation used for calculating the data value for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_HighAlarm">HighAlarm</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">ValueAboveHiHiAlarm</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_HighRange">HighRange</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">UnreasonableHigh</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_HighWarning">HighWarning</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">ValueAboveHiAlarm</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_InputPointers">InputPointers</a></td><td>
Gets or sets the historian identifiers being used in the <a href="P_GSF_Historian_Files_MetadataRecordComposedFields_Equation">Equation</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_LowAlarm">LowAlarm</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">ValueBelowLoLoAlarm</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_LowRange">LowRange</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">UnreasonableLow</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordComposedFields_LowWarning">LowWarning</a></td><td>
Gets or sets the value above which archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is assigned a quality of <a href="T_GSF_Historian_Quality">ValueBelowLoAlarm</a>.</td></tr></table>&nbsp;
<a href="#metadatarecordcomposedfields-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecordComposedFields_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the MetadataRecordComposedFields and copies it into the given buffer, for <a href="P_GSF_Historian_Files_MetadataRecordComposedFields_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecordComposedFields_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes MetadataRecordComposedFields from the specified *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#metadatarecordcomposedfields-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_MetadataRecordComposedFields_FixedLength">FixedLength</a></td><td>
Specifies the number of bytes in the binary image of MetadataRecordComposedFields.</td></tr></table>&nbsp;
<a href="#metadatarecordcomposedfields-class">Back to Top</a>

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
<a href="#metadatarecordcomposedfields-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_MetadataRecord">GSF.Historian.Files.MetadataRecord</a><br />