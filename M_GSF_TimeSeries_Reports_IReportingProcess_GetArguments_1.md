# IReportingProcess.GetArguments Method (DateTime, Boolean)
 

Gets the command line arguments for the reporting process for a given report date.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetArguments(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> reportDate,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> emailReport
)
```

**VB**<br />
``` VB
Function GetArguments ( 
	reportDate As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	emailReport As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetArguments(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> reportDate, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> emailReport
)
```

**F#**<br />
``` F#
abstract GetArguments : 
        reportDate : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        emailReport : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetArguments(reportDate, emailReport);
```


#### Parameters
&nbsp;<dl><dt>reportDate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The date of the report to be generated.</dd><dt>emailReport</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if report should be e-mailed, if enabled.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Reports.IReportingProcess.GetArguments(System.DateTime,System.Boolean)"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess Interface</a><br /><a href="Overload_GSF_TimeSeries_Reports_IReportingProcess_GetArguments">GetArguments Overload</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />