# MultipleDestinationExporter.ExportData Method (String)
 

Start multiple file export.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExportData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileData
)
```

**VB**<br />
``` VB
Public Sub ExportData ( 
	fileData As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void ExportData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileData
)
```

**F#**<br />
``` F#
member ExportData : 
        fileData : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExportData(fileData);
```


#### Parameters
&nbsp;<dl><dt>fileData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text based data to export to each destination.</dd></dl>

## Remarks
This is assumed to be the full content of the file to export. This class does not queue data since the export is not intended to append to an existing file but rather replace an existing one.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="Overload_GSF_IO_MultipleDestinationExporter_ExportData">ExportData Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />