# ReportingProcessCollection.LoadImplementations Method 
 

Loads available <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> implementations.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection</a> LoadImplementations(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Shared Function LoadImplementations ( 
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
) As <a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection</a>^ LoadImplementations(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
static member LoadImplementations : 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> <a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Reports.ReportingProcessCollection.LoadImplementations = function(exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Exception handler, if any, to call when type creation fails; otherwise, if `null` any exceptions will be thrown.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection</a><br />New collection of <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> implementations.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />