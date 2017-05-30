# SerializableMetadata Constructor (MetadataFile)
 

Initializes a new instance of the <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SerializableMetadata(
	<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> metadataFile
)
```

**VB**<br />
``` VB
Public Sub New ( 
	metadataFile As <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>
)
```

**C++**<br />
``` C++
public:
SerializableMetadata(
	<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>^ metadataFile
)
```

**F#**<br />
``` F#
new : 
        metadataFile : <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> -> SerializableMetadata
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableMetadata = function(metadataFile);
```


#### Parameters
&nbsp;<dl><dt>metadataFile</dt><dd>Type: <a href="T_GSF_Historian_Files_MetadataFile">GSF.Historian.Files.MetadataFile</a><br /><a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> object from which <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> is to be initialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*metadataFile* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*metadataFile* is closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata Class</a><br /><a href="Overload_GSF_Historian_DataServices_SerializableMetadata__ctor">SerializableMetadata Overload</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />