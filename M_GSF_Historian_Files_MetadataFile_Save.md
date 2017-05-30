# MetadataFile.Save Method 
 

Saves records loaded in memory to disk.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Save()
```

**VB**<br />
``` VB
Public Overrides Sub Save
```

**C++**<br />
``` C++
public:
virtual void Save() override
```

**F#**<br />
``` F#
abstract Save : unit -> unit 
override Save : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Save();
```


## Remarks
<a href="M_GSF_IO_IsamDataFileBase_1_Save">Save()</a> is equivalent to <a href="http://msdn2.microsoft.com/en-us/library/2bw4h516" target="_blank">Flush()</a> when records are not loaded in memory.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />