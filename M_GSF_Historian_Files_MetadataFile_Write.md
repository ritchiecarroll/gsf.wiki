# MetadataFile.Write Method (IEnumerable(MetadataRecord))
 

Writes specified records to disk if records were not loaded in memory otherwise updates the records in memory.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> records
)
```

**VB**<br />
``` VB
Public Overrides Sub Write ( 
	records As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)
)
```

**C++**<br />
``` C++
public:
virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^>^ records
) override
```

**F#**<br />
``` F#
abstract Write : 
        records : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> -> unit 
override Write : 
        records : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Write(records);
```


#### Parameters
&nbsp;<dl><dt>records</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)<br />Records to be written.</dd></dl>

## Remarks
This operation will causes existing records to be deleted and replaced with the ones specified.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataFile_Write">Write Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />