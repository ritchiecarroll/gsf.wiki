# PerformanceMonitor.IOUsage Property 
 

Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the rate at which the monitored process is issuing bytes to I/O operations that do not involve data such as control operations.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> IOUsage { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IOUsage As <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>^ IOUsage {
	<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>^ get ();
}
```

**F#**<br />
``` F#
member IOUsage : <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_IOUsage();

```


#### Property Value
Type: <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>

## Remarks
This <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> is added by default.

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />