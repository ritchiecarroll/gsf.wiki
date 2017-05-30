# ExporterBase.Exports Property 
 

Gets the <a href="T_GSF_Historian_Exporters_Export">Export</a>s associated with the exporter.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> Exports { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Exports As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_Exporters_Export">Export</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ Exports {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Exports : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> with get
override Exports : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_Exports();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_Exporters_Export">Export</a>)

#### Implements
<a href="P_GSF_Historian_Exporters_IExporter_Exports">IExporter.Exports</a><br />

## Remarks
WARNING: Exports is thread unsafe. Synchronized access is required.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />