# MetadataFile.Read Method 
 

Reads file records from disk if records were not loaded in memory otherwise returns the records in memory.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> Read()
```

**VB**<br />
``` VB
Public Overrides Function Read As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^>^ Read() override
```

**F#**<br />
``` F#
abstract Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> 
override Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> 
```

**JavaScript**<br />
``` JavaScript
function Read();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)<br />Records of the file.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataFile_Read">Read Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />