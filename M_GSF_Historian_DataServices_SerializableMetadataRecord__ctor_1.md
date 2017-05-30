# SerializableMetadataRecord Constructor (MetadataRecord)
 

Initializes a new instance of the <a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SerializableMetadataRecord(
	<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> metadataRecord
)
```

**VB**<br />
``` VB
Public Sub New ( 
	metadataRecord As <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>
)
```

**C++**<br />
``` C++
public:
SerializableMetadataRecord(
	<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^ metadataRecord
)
```

**F#**<br />
``` F#
new : 
        metadataRecord : <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> -> SerializableMetadataRecord
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableMetadataRecord = function(metadataRecord);
```


#### Parameters
&nbsp;<dl><dt>metadataRecord</dt><dd>Type: <a href="T_GSF_Historian_Files_MetadataRecord">GSF.Historian.Files.MetadataRecord</a><br /><a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> from which <a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a> is to be initialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*metadataRecord* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord Class</a><br /><a href="Overload_GSF_Historian_DataServices_SerializableMetadataRecord__ctor">SerializableMetadataRecord Overload</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />