# ArchiveFile.WriteData Method (IEnumerable(IDataPoint))
 

Writes the specified *dataPoints* to the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> dataPoints
)
```

**VB**<br />
``` VB
Public Sub WriteData ( 
	dataPoints As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
public:
void WriteData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ dataPoints
)
```

**F#**<br />
``` F#
member WriteData : 
        dataPoints : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 

```

**JavaScript**<br />
``` JavaScript
function WriteData(dataPoints);
```


#### Parameters
&nbsp;<dl><dt>dataPoints</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br /><a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> points to be written.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveFile_WriteData">WriteData Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />