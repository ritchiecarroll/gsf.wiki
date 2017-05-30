# StateRecordDataPoint Class
 

Represents time-series data stored in <a href="T_GSF_Historian_Files_StateFile">StateFile</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Historian_Files_ArchiveDataPoint">GSF.Historian.Files.ArchiveDataPoint</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Files.StateRecordDataPoint<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class StateRecordDataPoint : <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>
```

**VB**<br />
``` VB
Public Class StateRecordDataPoint
	Inherits <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>
```

**C++**<br />
``` C++
public ref class StateRecordDataPoint : public <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>
```

**F#**<br />
``` F#
type StateRecordDataPoint =  
    class
        inherit <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.StateRecordDataPoint = function();

Type.createClass(
	'GSF.Historian.Files.StateRecordDataPoint',
	<a href="T_GSF_Historian_Files_ArchiveDataPoint">GSF.Historian.Files.ArchiveDataPoint</a>);
```

The StateRecordDataPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint__ctor_1">StateRecordDataPoint(Int32)</a></td><td>
Initializes a new instance of the StateRecordDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint__ctor">StateRecordDataPoint(IDataPoint)</a></td><td>
Initializes a new instance of the StateRecordDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint__ctor_2">StateRecordDataPoint(Int32, TimeTag, Single, Quality)</a></td><td>
Initializes a new instance of the StateRecordDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint__ctor_3">StateRecordDataPoint(Int32, Byte[], Int32, Int32)</a></td><td>
Initializes a new instance of the StateRecordDataPoint class.</td></tr></table>&nbsp;
<a href="#staterecorddatapoint-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecordDataPoint_BinaryLength">BinaryLength</a></td><td>
Gets the length of the StateRecordDataPoint.
 (Overrides <a href="P_GSF_Historian_Files_ArchiveDataPoint_BinaryLength">ArchiveDataPoint.BinaryLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecordDataPoint_DaylightSavingsTime">DaylightSavingsTime</a></td><td>
Gets a boolean value that indicates whether daylight savings time is in effect.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a></td><td>
Gets or sets the 32-bit word used for storing data of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_HistorianID">HistorianID</a></td><td>
Gets or sets the historian identifier of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_IsEmpty">IsEmpty</a></td><td>
Gets a boolean value that indicates whether <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> contains any data.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Metadata">Metadata</a></td><td>
Gets or sets the associated <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> with this <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a> of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecordDataPoint_Time">Time</a></td><td>
Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of StateRecordDataPoint.
 (Overrides <a href="P_GSF_Historian_Files_ArchiveDataPoint_Time">ArchiveDataPoint.Time</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecordDataPoint_TimeZoneIndex">TimeZoneIndex</a></td><td>
Gets or sets the 0-based index of the time-zone for the <a href="P_GSF_Historian_Files_StateRecordDataPoint_Time">Time</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Value">Value</a></td><td>
Gets or sets the floating-point value of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr></table>&nbsp;
<a href="#staterecorddatapoint-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_CompareTo">CompareTo</a></td><td>
Compares the current <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object to *obj*.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_Equals">Equals</a></td><td>
Determines whether the current <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object is equal to *obj*.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the StateRecordDataPoint and copies it into the given buffer, for <a href="P_GSF_Historian_Files_StateRecordDataPoint_BinaryLength">BinaryLength</a> bytes.
 (Overrides <a href="M_GSF_Historian_Files_ArchiveDataPoint_GenerateBinaryImage">ArchiveDataPoint.GenerateBinaryImage(Byte[], Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_StateRecordDataPoint_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes StateRecordDataPoint from the specified *buffer*.
 (Overrides <a href="M_GSF_Historian_Files_ArchiveDataPoint_ParseBinaryImage">ArchiveDataPoint.ParseBinaryImage(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString">ToString()</a></td><td>
Returns the text representation of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns the text representation of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object using the specified *provider*.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_2">ToString(String)</a></td><td>
Returns the text representation of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object in the specified *format*.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns the text representation of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> object in the specified *format* using the specified *provider*.
 (Inherited from <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.)</td></tr></table>&nbsp;
<a href="#staterecorddatapoint-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_StateRecordDataPoint_DstMask">DstMask</a></td><td>
Specifies the bit-mask for <a href="P_GSF_Historian_Files_StateRecordDataPoint_DaylightSavingsTime">DaylightSavingsTime</a> stored in <a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_StateRecordDataPoint_FixedLength">FixedLength</a></td><td>
Specifies the number of bytes in the binary image of StateRecordDataPoint.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_StateRecordDataPoint_TziMask">TziMask</a></td><td>
Specifies the bit-mask for <a href="P_GSF_Historian_Files_StateRecordDataPoint_TimeZoneIndex">TimeZoneIndex</a> stored in <a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a>.</td></tr></table>&nbsp;
<a href="#staterecorddatapoint-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#staterecorddatapoint-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_StateFile">GSF.Historian.Files.StateFile</a><br /><a href="T_GSF_Historian_Files_StateRecord">GSF.Historian.Files.StateRecord</a><br /><a href="T_GSF_Historian_Files_StateRecordSummary">GSF.Historian.Files.StateRecordSummary</a><br />