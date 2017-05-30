# MetadataService.WriteMetadataAsJson Method 
 

Writes *metadata* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteMetadataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> metadata
)
```

**VB**<br />
``` VB
Public Sub WriteMetadataAsJson ( 
	metadata As <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>
)
```

**C++**<br />
``` C++
public:
virtual void WriteMetadataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>^ metadata
) sealed
```

**F#**<br />
``` F#
abstract WriteMetadataAsJson : 
        metadata : <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> -> unit 
override WriteMetadataAsJson : 
        metadata : <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WriteMetadataAsJson(metadata);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableMetadata">GSF.Historian.DataServices.SerializableMetadata</a><br />An <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> object.</dd></dl>

#### Implements
<a href="M_GSF_Historian_DataServices_IMetadataService_WriteMetadataAsJson">IMetadataService.WriteMetadataAsJson(SerializableMetadata)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_MetadataService">MetadataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />