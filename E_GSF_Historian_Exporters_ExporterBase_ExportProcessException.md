# ExporterBase.ExportProcessException Event
 

Occurs when the exporter fails to process an <a href="T_GSF_Historian_Exporters_Export">Export</a> due to an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>> ExportProcessException
```

**VB**<br />
``` VB
Public Event ExportProcessException As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Historian_Exporters_Export">Export</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ ExportProcessException {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ExportProcessException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>
override ExportProcessException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_Exporters_Export">Export</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ExportProcessException(value);
function remove_ExportProcessException(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Historian_Exporters_Export">Export</a>))

#### Implements
<a href="E_GSF_Historian_Exporters_IExporter_ExportProcessException">IExporter.ExportProcessException</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_Historian_Exporters_Export">Export</a> that the exporter failed to process.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />