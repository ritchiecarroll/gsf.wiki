# RawDataExporter.ProcessRealTimeData Method 
 

Handles the <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event for all the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ProcessRealTimeData(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>> e
)
```

**VB**<br />
``` VB
Protected Overrides Sub ProcessRealTimeData ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessRealTimeData(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ e
) override
```

**F#**<br />
``` F#
abstract ProcessRealTimeData : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>> -> unit 
override ProcessRealTimeData : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessRealTimeData(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br /><a href="T_GSF_Historian_DataListener">DataListener</a> object that raised the event.</dd><dt>e</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))<br /><a href="T_GSF_EventArgs_1">EventArgs(T)</a> object where <a href="F_GSF_EventArgs_1_Argument">Argument</a> is the collection of real-time time-sereis data received.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />