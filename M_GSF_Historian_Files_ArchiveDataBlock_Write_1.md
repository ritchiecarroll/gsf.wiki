# ArchiveDataBlock.Write Method (IDataPoint, Exception)
 

Writes the *dataPoint* to the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Write(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint,
	out <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Public Function Write ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Write(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^% exception
)
```

**F#**<br />
``` F#
member Write : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> * 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Write(dataPoint, exception);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to write.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Any <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> that may have been encountered while writing.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if data point was written; otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveDataBlock_Write">Write Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />