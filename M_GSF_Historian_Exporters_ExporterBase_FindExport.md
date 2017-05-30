# ExporterBase.FindExport Method 
 

Returns the <a href="T_GSF_Historian_Exporters_Export">Export</a> for the specified *exportName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Exporters_Export">Export</a> FindExport(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> exportName
)
```

**VB**<br />
``` VB
Public Function FindExport ( 
	exportName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_Exporters_Export">Export</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_Exporters_Export">Export</a>^ FindExport(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ exportName
)
```

**F#**<br />
``` F#
member FindExport : 
        exportName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_Exporters_Export">Export</a> 

```

**JavaScript**<br />
``` JavaScript
function FindExport(exportName);
```


#### Parameters
&nbsp;<dl><dt>exportName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_Export_Name">Name</a> of the <a href="T_GSF_Historian_Exporters_Export">Export</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Exporters_Export">Export</a><br />An <a href="T_GSF_Historian_Exporters_Export">Export</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />