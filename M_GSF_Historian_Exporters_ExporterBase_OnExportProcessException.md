# ExporterBase.OnExportProcessException Method 
 

Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnExportProcessException(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnExportProcessException ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>,
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnExportProcessException(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception
)
```

**F#**<br />
``` F#
abstract OnExportProcessException : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnExportProcessException : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnExportProcessException(export, exception);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> to send to <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a> event.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to send to <a href="E_GSF_Historian_Exporters_ExporterBase_ExportProcessException">ExportProcessException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />