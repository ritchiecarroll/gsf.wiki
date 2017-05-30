# ArchiveDataPoint Class
 

Represents time-series data stored in <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.ArchiveDataPoint<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Files_StateRecordDataPoint">GSF.Historian.Files.StateRecordDataPoint</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketType101DataPoint">GSF.Historian.Packets.PacketType101DataPoint</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ArchiveDataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**VB**<br />
``` VB
Public Class ArchiveDataPoint
	Implements <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**C++**<br />
``` C++
public ref class ArchiveDataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**F#**<br />
``` F#
type ArchiveDataPoint =  
    class
        interface <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveDataPoint = function();

Type.createClass(
	'GSF.Historian.Files.ArchiveDataPoint',
	null,
	<a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>);
```

The ArchiveDataPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor_3">ArchiveDataPoint(Int32)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor">ArchiveDataPoint(IDataPoint)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor_1">ArchiveDataPoint(IMeasurement)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class from a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor_2">ArchiveDataPoint(IMeasurement, Quality)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class from a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor_4">ArchiveDataPoint(Int32, TimeTag, Single, Quality)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint__ctor_5">ArchiveDataPoint(Int32, Byte[], Int32, Int32)</a></td><td>
Initializes a new instance of the ArchiveDataPoint class.</td></tr></table>&nbsp;
<a href="#archivedatapoint-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_BinaryLength">BinaryLength</a></td><td>
Gets the length of the ArchiveDataPoint.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a></td><td>
Gets or sets the 32-bit word used for storing data of ArchiveDataPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_HistorianID">HistorianID</a></td><td>
Gets or sets the historian identifier of ArchiveDataPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_IsEmpty">IsEmpty</a></td><td>
Gets a boolean value that indicates whether ArchiveDataPoint contains any data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Metadata">Metadata</a></td><td>
Gets or sets the associated <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> with this ArchiveDataPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a> of ArchiveDataPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Time">Time</a></td><td>
Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of ArchiveDataPoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataPoint_Value">Value</a></td><td>
Gets or sets the floating-point value of ArchiveDataPoint.</td></tr></table>&nbsp;
<a href="#archivedatapoint-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_CompareTo">CompareTo</a></td><td>
Compares the current ArchiveDataPoint object to *obj*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_Equals">Equals</a></td><td>
Determines whether the current ArchiveDataPoint object is equal to *obj*.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the ArchiveDataPoint and copies it into the given buffer, for <a href="P_GSF_Historian_Files_ArchiveDataPoint_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current ArchiveDataPoint object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes ArchiveDataPoint from the specified *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString">ToString()</a></td><td>
Returns the text representation of ArchiveDataPoint object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns the text representation of ArchiveDataPoint object using the specified *provider*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_2">ToString(String)</a></td><td>
Returns the text representation of ArchiveDataPoint object in the specified *format*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataPoint_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns the text representation of ArchiveDataPoint object in the specified *format* using the specified *provider*.</td></tr></table>&nbsp;
<a href="#archivedatapoint-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveDataPoint_FixedLength">FixedLength</a></td><td>
Specifies the number of bytes in the binary image of ArchiveDataPoint.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveDataPoint_MillisecondMask">MillisecondMask</a></td><td>
Specifies the bit-mask for <a href="T_GSF_Historian_TimeTag">TimeTag</a> milliseconds stored in <a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a>.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveDataPoint_QualityMask">QualityMask</a></td><td>
Specifies the bit-mask for <a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a> stored in <a href="P_GSF_Historian_Files_ArchiveDataPoint_Flags">Flags</a>.</td></tr></table>&nbsp;
<a href="#archivedatapoint-class">Back to Top</a>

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
<a href="#archivedatapoint-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_ArchiveFile">GSF.Historian.Files.ArchiveFile</a><br /><a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">GSF.Historian.Files.ArchiveFileAllocationTable</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlock">GSF.Historian.Files.ArchiveDataBlock</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">GSF.Historian.Files.ArchiveDataBlockPointer</a><br />