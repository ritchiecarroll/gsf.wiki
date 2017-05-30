# ReportingProcessCollection.FindReportType Method 
 

Finds the <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> for the specified *reportType* name.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> FindReportType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> reportType
)
```

**VB**<br />
``` VB
Public Function FindReportType ( 
	reportType As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>^ FindReportType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ reportType
)
```

**F#**<br />
``` F#
member FindReportType : 
        reportType : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> 

```

**JavaScript**<br />
``` JavaScript
function FindReportType(reportType);
```


#### Parameters
&nbsp;<dl><dt>reportType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the report type to find.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a><br />The <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> for the specified *reportType* name, if found; otherwise, `null` if not found.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />