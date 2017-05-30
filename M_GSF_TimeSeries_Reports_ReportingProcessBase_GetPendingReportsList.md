# ReportingProcessBase.GetPendingReportsList Method 
 

Returns the list of reports which are in the queue but are yet to be generated.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> GetPendingReportsList()
```

**VB**<br />
``` VB
Public Function GetPendingReportsList As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetPendingReportsList() sealed
```

**F#**<br />
``` F#
abstract GetPendingReportsList : unit -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 
override GetPendingReportsList : unit -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 
```

**JavaScript**<br />
``` JavaScript
function GetPendingReportsList();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The list of pending reports.

#### Implements
<a href="M_GSF_TimeSeries_Reports_IReportingProcess_GetPendingReportsList">IReportingProcess.GetPendingReportsList()</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessBase">ReportingProcessBase Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />