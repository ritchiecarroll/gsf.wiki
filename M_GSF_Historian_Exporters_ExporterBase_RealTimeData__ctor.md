# ExporterBase.RealTimeData Constructor 
 

Initializes a new instance of the <a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RealTimeData(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export,
	<a href="T_GSF_Historian_DataListener">DataListener</a> listener,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> data
)
```

**VB**<br />
``` VB
Public Sub New ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>,
	listener As <a href="T_GSF_Historian_DataListener">DataListener</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
public:
RealTimeData(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export, 
	<a href="T_GSF_Historian_DataListener">DataListener</a>^ listener, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ data
)
```

**F#**<br />
``` F#
new : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> * 
        listener : <a href="T_GSF_Historian_DataListener">DataListener</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> RealTimeData
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.RealTimeData = function(export, listener, data);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br />The <a href="F_GSF_Historian_Exporters_ExporterBase_RealTimeData_Export">Export</a> to which the *data* belongs.</dd><dt>listener</dt><dd>Type: <a href="T_GSF_Historian_DataListener">GSF.Historian.DataListener</a><br />The <a href="T_GSF_Historian_DataListener">DataListener</a> that provided the *data*.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />The real-time time-series data received by the *listener*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase_RealTimeData">ExporterBase.RealTimeData Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />