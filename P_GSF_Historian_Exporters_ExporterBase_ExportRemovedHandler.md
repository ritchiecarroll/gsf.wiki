# ExporterBase.ExportRemovedHandler Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when an existing <a href="T_GSF_Historian_Exporters_Export">Export</a> is removed from the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> ExportRemovedHandler { get; set; }
```

**VB**<br />
``` VB
Protected Property ExportRemovedHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_Historian_Exporters_Export">Export</a>)
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ ExportRemovedHandler {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ value);
}
```

**F#**<br />
``` F#
member ExportRemovedHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ExportRemovedHandler();
function set_ExportRemovedHandler(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_Historian_Exporters_Export">Export</a>)

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />