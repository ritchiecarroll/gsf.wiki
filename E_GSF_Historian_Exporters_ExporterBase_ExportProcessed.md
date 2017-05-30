# ExporterBase.ExportProcessed Event
 

Occurs when the exporter finishes processing an <a href="T_GSF_Historian_Exporters_Export">Export</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>> ExportProcessed
```

**VB**<br />
``` VB
Public Event ExportProcessed As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Historian_Exporters_Export">Export</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ ExportProcessed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ExportProcessed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>
override ExportProcessed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ExportProcessed(value);
function remove_ExportProcessed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Historian_Exporters_Export">Export</a>))

#### Implements
<a href="E_GSF_Historian_Exporters_IExporter_ExportProcessed">IExporter.ExportProcessed</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_Historian_Exporters_Export">Export</a> that the exporter finished processing.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />