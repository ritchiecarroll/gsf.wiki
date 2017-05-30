# ReportingProcessBase.ReportType Property 
 

Gets report type, i.e., basically the report name associated with this reporting process.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ReportType { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ReportType As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ReportType {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract ReportType : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
override ReportType : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ReportType();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_TimeSeries_Reports_IReportingProcess_ReportType">IReportingProcess.ReportType</a><br />

## Remarks
This value is passed to StatHistorianReportGenerator as "reportType" parameter.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessBase">ReportingProcessBase Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />