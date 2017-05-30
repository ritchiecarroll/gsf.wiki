# ReportingProcessBase.IdleReportLifetime Property 
 

Gets or sets the minimum lifetime of a report since the last time it was accessed, in days.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> IdleReportLifetime { get; set; }
```

**VB**<br />
``` VB
Public Property IdleReportLifetime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> IdleReportLifetime {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract IdleReportLifetime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
override IdleReportLifetime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_IdleReportLifetime();
function set_IdleReportLifetime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_TimeSeries_Reports_IReportingProcess_IdleReportLifetime">IReportingProcess.IdleReportLifetime</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessBase">ReportingProcessBase Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />