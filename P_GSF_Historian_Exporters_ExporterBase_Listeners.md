# ExporterBase.Listeners Property 
 

Gets the <a href="T_GSF_Historian_DataListener">DataListener</a>s providing real-time time-series data to the exporter.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_DataListener">DataListener</a>> Listeners { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Listeners As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_DataListener">DataListener</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_DataListener">DataListener</a>^>^ Listeners {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_DataListener">DataListener</a>^>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Listeners : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_DataListener">DataListener</a>> with get
override Listeners : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_DataListener">DataListener</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_Listeners();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_DataListener">DataListener</a>)

#### Implements
<a href="P_GSF_Historian_Exporters_IExporter_Listeners">IExporter.Listeners</a><br />

## Remarks
WARNING: Listeners is thread unsafe. Synchronized access is required.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />