# RollingHistoryExporter.ProcessExport Method (Export)
 

Processes the *export* using the current <a href="P_GSF_Historian_DataListener_Data">Data</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ProcessExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export
)
```

**VB**<br />
``` VB
Protected Overrides Sub ProcessExport ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export
) override
```

**F#**<br />
``` F#
abstract ProcessExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> unit 
override ProcessExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessExport(export);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> to be processed.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td><b>OutputFile</b>, <b>OutputFormat</b> or <b>OutputTimespan</b> setting is missing from the <a href="P_GSF_Historian_Exporters_Export_Settings">Settings</a> of the *export*.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RollingHistoryExporter">RollingHistoryExporter Class</a><br /><a href="Overload_GSF_Historian_Exporters_RollingHistoryExporter_ProcessExport">ProcessExport Overload</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />