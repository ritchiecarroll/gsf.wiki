# ExporterBase.OnExportProcessed Method 
 

Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnExportProcessed(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnExportProcessed ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnExportProcessed(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export
)
```

**F#**<br />
``` F#
abstract OnExportProcessed : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> unit 
override OnExportProcessed : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnExportProcessed(export);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> to send to <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessed">ExportProcessed</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />