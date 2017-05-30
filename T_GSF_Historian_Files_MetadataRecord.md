# MetadataRecord Class
 

Represents a record in the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> that contains the various attributes associates to a <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.MetadataRecord<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MetadataRecord : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**VB**<br />
``` VB
Public Class MetadataRecord
	Implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**C++**<br />
``` C++
public ref class MetadataRecord : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**F#**<br />
``` F#
type MetadataRecord =  
    class
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataRecord = function();

Type.createClass(
	'GSF.Historian.Files.MetadataRecord',
	null,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>);
```

The MetadataRecord type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord__ctor">MetadataRecord(Int32, MetadataFileLegacyMode)</a></td><td>
Initializes a new instance of the MetadataRecord class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord__ctor_1">MetadataRecord(Int32, MetadataFileLegacyMode, Byte[], Int32, Int32)</a></td><td>
Initializes a new instance of the MetadataRecord class.</td></tr></table>&nbsp;
<a href="#metadatarecord-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_AlarmEmails">AlarmEmails</a></td><td>
Gets or sets a comma-separated list of email addresses that will receive alarm notification email messages based on the <a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a> settings for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordAlarmFlags">MetadataRecordAlarmFlags</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_AlarmPagers">AlarmPagers</a></td><td>
Gets or sets a comma-separated list of pager numbers that will receive alarm notification text messages based on the <a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a> settings for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_AlarmPhones">AlarmPhones</a></td><td>
Gets or sets a comma-separated list of phone numbers that will receive alarm notification voice messages based on the <a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a> settings for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_AnalogFields">AnalogFields</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordAnalogFields">MetadataRecordAnalogFields</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_BinaryLength">BinaryLength</a></td><td>
Gets the length of the MetadataRecord.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_ComposedFields">ComposedFields</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordComposedFields">MetadataRecordComposedFields</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_CompressionMaxTime">CompressionMaxTime</a></td><td>
Gets or sets the maximum time (in seconds) after which data is to be archived for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_CompressionMinTime">CompressionMinTime</a></td><td>
Gets or sets the minimum allowable time (in seconds) between archived data for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_ConstantFields">ConstantFields</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordConstantFields">MetadataRecordConstantFields</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_CurrentData">CurrentData</a></td><td>
Gets or sets the time, value and quality of the most current data received for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Description">Description</a></td><td>
Gets or sets the description associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_DigitalFields">DigitalFields</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordDigitalFields">MetadataRecordDigitalFields</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_EmailTime">EmailTime</a></td><td>
Gets or sets the data and time when an alarm notification is sent based on the <a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a> settings for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_GeneralFlags">GeneralFlags</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordGeneralFlags">MetadataRecordGeneralFlags</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_HardwareInfo">HardwareInfo</a></td><td>
Gets or sets hardware information associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a></td><td>
Gets the historian identifier of MetadataRecord.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Name">Name</a></td><td>
Gets or sets a alpha-numeric name for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_PlantCode">PlantCode</a></td><td>
Gets or sets the name of the plant to which the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a> is associated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Remarks">Remarks</a></td><td>
Gets or sets any remarks associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_ScanRate">ScanRate</a></td><td>
Gets or sets the rate at which the source device scans and sends data for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_SecurityFlags">SecurityFlags</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataRecordSecurityFlags">MetadataRecordSecurityFlags</a> associated with the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_SourceID">SourceID</a></td><td>
Gets or sets the numeric identifier of the data source for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Summary">Summary</a></td><td>
Gets the <a href="T_GSF_Historian_Files_MetadataRecordSummary">MetadataRecordSummary</a> object for MetadataRecord.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Synonym1">Synonym1</a></td><td>
Gets or sets an alternate <a href="P_GSF_Historian_Files_MetadataRecord_Name">Name</a> for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Synonym2">Synonym2</a></td><td>
Gets or sets an alternate <a href="P_GSF_Historian_Files_MetadataRecord_Name">Name</a> for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_Synonym3">Synonym3</a></td><td>
Gets or sets an alternate <a href="P_GSF_Historian_Files_MetadataRecord_Name">Name</a> for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_SystemName">SystemName</a></td><td>
Gets or sets the alpha-numeric system identifier for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecord_UnitNumber">UnitNumber</a></td><td>
Gets or sets the unit (i.e. generator) to which the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a> is associated.</td></tr></table>&nbsp;
<a href="#metadatarecord-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_CompareTo">CompareTo</a></td><td>
Compares the current MetadataRecord object to *obj*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_Equals">Equals</a></td><td>
Determines whether the current MetadataRecord object is equal to *obj*.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the MetadataRecord and copies it into the given buffer, for <a href="P_GSF_Historian_Files_MetadataRecord_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current MetadataRecord object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes MetadataRecord from the specified *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecord_ToString">ToString</a></td><td>
Returns the text representation of MetadataRecord object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#metadatarecord-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_MetadataRecord_FixedLength">FixedLength</a></td><td>
Specifies the number of bytes in the binary image of MetadataRecord.</td></tr></table>&nbsp;
<a href="#metadatarecord-class">Back to Top</a>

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
<a href="#metadatarecord-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_MetadataFile">GSF.Historian.Files.MetadataFile</a><br /><a href="T_GSF_Historian_Files_MetadataRecordAlarmFlags">GSF.Historian.Files.MetadataRecordAlarmFlags</a><br /><a href="T_GSF_Historian_Files_MetadataRecordGeneralFlags">GSF.Historian.Files.MetadataRecordGeneralFlags</a><br /><a href="T_GSF_Historian_Files_MetadataRecordSecurityFlags">GSF.Historian.Files.MetadataRecordSecurityFlags</a><br /><a href="T_GSF_Historian_Files_MetadataRecordAnalogFields">GSF.Historian.Files.MetadataRecordAnalogFields</a><br /><a href="T_GSF_Historian_Files_MetadataRecordComposedFields">GSF.Historian.Files.MetadataRecordComposedFields</a><br /><a href="T_GSF_Historian_Files_MetadataRecordConstantFields">GSF.Historian.Files.MetadataRecordConstantFields</a><br /><a href="T_GSF_Historian_Files_MetadataRecordDigitalFields">GSF.Historian.Files.MetadataRecordDigitalFields</a><br /><a href="T_GSF_Historian_Files_MetadataRecordSummary">GSF.Historian.Files.MetadataRecordSummary</a><br />