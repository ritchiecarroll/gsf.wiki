# ExporterBase.ProcessExport Method (Export)
 

When overridden in a derived class, processes the *export* using the current <a href="P_GSF_Historian_DataListener_Data">Data</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void ProcessExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export
)
```

**VB**<br />
``` VB
Protected MustOverride Sub ProcessExport ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessExport(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export
) abstract
```

**F#**<br />
``` F#
abstract ProcessExport : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ProcessExport(export);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> to be processed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="Overload_GSF_Historian_Exporters_ExporterBase_ProcessExport">ProcessExport Overload</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />