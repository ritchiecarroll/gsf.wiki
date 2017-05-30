# ReportingProcessBase.GenerateReport Method 
 

Queues up a report to be generated on a separate thread.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void GenerateReport(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> reportDate,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> emailReport
)
```

**VB**<br />
``` VB
Public Sub GenerateReport ( 
	reportDate As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	emailReport As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
virtual void GenerateReport(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> reportDate, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> emailReport
) sealed
```

**F#**<br />
``` F#
abstract GenerateReport : 
        reportDate : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        emailReport : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 
override GenerateReport : 
        reportDate : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        emailReport : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function GenerateReport(reportDate, emailReport);
```


#### Parameters
&nbsp;<dl><dt>reportDate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The date of the report to be generated.</dd><dt>emailReport</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if report should be e-mailed, if enabled.</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Reports_IReportingProcess_GenerateReport">IReportingProcess.GenerateReport(DateTime, Boolean)</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessBase">ReportingProcessBase Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />