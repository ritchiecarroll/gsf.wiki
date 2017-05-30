# ExporterBase.ProcessExport Method (String)
 

Processes <a href="T_GSF_Historian_Exporters_Export">Export</a> with the specified *exportName*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ProcessExport(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> exportName
)
```

**VB**<br />
``` VB
Public Sub ProcessExport ( 
	exportName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
virtual void ProcessExport(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ exportName
) sealed
```

**F#**<br />
``` F#
abstract ProcessExport : 
        exportName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override ProcessExport : 
        exportName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessExport(exportName);
```


#### Parameters
&nbsp;<dl><dt>exportName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_Export_Name">Name</a> of the <a href="T_GSF_Historian_Exporters_Export">Export</a> to be processed.</dd></dl>

#### Implements
<a href="M_GSF_Historian_Exporters_IExporter_ProcessExport">IExporter.ProcessExport(String)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td><a href="T_GSF_Historian_Exporters_Export">Export</a> does not exist for the specified *exportName*.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="Overload_GSF_Historian_Exporters_ExporterBase_ProcessExport">ProcessExport Overload</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />