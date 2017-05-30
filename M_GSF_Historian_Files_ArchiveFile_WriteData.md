# ArchiveFile.WriteData Method (IDataPoint)
 

Writes the specified *dataPoint* to the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteData(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint
)
```

**VB**<br />
``` VB
Public Sub WriteData ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
)
```

**C++**<br />
``` C++
public:
virtual void WriteData(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint
) sealed
```

**F#**<br />
``` F#
abstract WriteData : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
override WriteData : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WriteData(dataPoint);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to be written.</dd></dl>

#### Implements
<a href="M_GSF_Historian_IArchive_WriteData">IArchive.WriteData(IDataPoint)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveFile_WriteData">WriteData Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />