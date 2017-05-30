# ExporterBase.ExportAddedHandler Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked when a new <a href="T_GSF_Historian_Exporters_Export">Export</a> is added to the <a href="P_GSF_Historian_Exporters_ExporterBase_Exports">Exports</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> ExportAddedHandler { get; set; }
```

**VB**<br />
``` VB
Protected Property ExportAddedHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_Historian_Exporters_Export">Export</a>)
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ ExportAddedHandler {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ value);
}
```

**F#**<br />
``` F#
member ExportAddedHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ExportAddedHandler();
function set_ExportAddedHandler(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_Historian_Exporters_Export">Export</a>)

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />