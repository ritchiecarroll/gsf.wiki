# MetadataService.ReadRangeMetadataAsJson Method 
 

Reads a subset of metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> ReadRangeMetadataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fromID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> toID
)
```

**VB**<br />
``` VB
Public Function ReadRangeMetadataAsJson ( 
	fromID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	toID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>^ ReadRangeMetadataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fromID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ toID
) sealed
```

**F#**<br />
``` F#
abstract ReadRangeMetadataAsJson : 
        fromID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        toID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> 
override ReadRangeMetadataAsJson : 
        fromID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        toID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> 
```

**JavaScript**<br />
``` JavaScript
function ReadRangeMetadataAsJson(fromID, toID);
```


#### Parameters
&nbsp;<dl><dt>fromID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Starting ID in the ID range for which metadata is to be read.</dd><dt>toID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Ending ID in the ID range for which metadata is to be read.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a><br />An <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> object.

#### Implements
<a href="M_GSF_Historian_DataServices_IMetadataService_ReadRangeMetadataAsJson">IMetadataService.ReadRangeMetadataAsJson(String, String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_MetadataService">MetadataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />