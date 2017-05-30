# MultipleDestinationExporter.ExportData Method (Byte[])
 

Start multiple file export.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExportData(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] fileData
)
```

**VB**<br />
``` VB
Public Sub ExportData ( 
	fileData As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
void ExportData(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ fileData
)
```

**F#**<br />
``` F#
member ExportData : 
        fileData : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExportData(fileData);
```


#### Parameters
&nbsp;<dl><dt>fileData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary data to export to each destination.</dd></dl>

## Remarks
This is assumed to be the full content of the file to export. This class does not queue data since the export is not intended to append to an existing file but rather replace an existing one.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="Overload_GSF_IO_MultipleDestinationExporter_ExportData">ExportData Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />