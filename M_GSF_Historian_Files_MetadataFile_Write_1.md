# MetadataFile.Write Method (Int32, MetadataRecord)
 

Writes specified record to disk if records were not loaded in memory otherwise updates the record in memory.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex,
	<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> record
)
```

**VB**<br />
``` VB
Public Overrides Sub Write ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	record As <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>
)
```

**C++**<br />
``` C++
public:
virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex, 
	<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^ record
) override
```

**F#**<br />
``` F#
abstract Write : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        record : <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> -> unit 
override Write : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        record : <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Write(recordIndex, record);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the record to be written.</dd><dt>record</dt><dd>Type: <a href="T_GSF_Historian_Files_MetadataRecord">GSF.Historian.Files.MetadataRecord</a><br />Record to be written.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataFile_Write">Write Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />