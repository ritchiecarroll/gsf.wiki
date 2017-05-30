# MetadataFile.Read Method (Int32)
 

Reads specified file record from disk if records were not loaded in memory otherwise returns the record in memory.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> Read(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
)
```

**VB**<br />
``` VB
Public Overrides Function Read ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^ Read(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
) override
```

**F#**<br />
``` F#
abstract Read : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> 
override Read : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> 
```

**JavaScript**<br />
``` JavaScript
function Read(recordIndex);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the record to be read.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a><br />Record with the specified ID if it exists; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataFile_Read">Read Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />