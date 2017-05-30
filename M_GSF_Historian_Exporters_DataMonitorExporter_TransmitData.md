# DataMonitorExporter.TransmitData Method 
 

Performs the transmission of time-series data for the *export*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void TransmitData(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> dataToTransmit
)
```

**VB**<br />
``` VB
Protected Overrides Sub TransmitData ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>,
	dataToTransmit As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void TransmitData(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ dataToTransmit
) override
```

**F#**<br />
``` F#
abstract TransmitData : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        dataToTransmit : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
override TransmitData : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        dataToTransmit : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function TransmitData(export, dataToTransmit);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> whose time-series data os to be transmitted.</dd><dt>dataToTransmit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />Collection of time-series data to be transmitted.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_DataMonitorExporter">DataMonitorExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />