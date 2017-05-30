# PerformanceMonitor Constructor (String, Double, Boolean)
 

Initializes a new instance of the <a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PerformanceMonitor(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> samplingInterval,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addDefaultCounters = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	samplingInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	Optional addDefaultCounters As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
public:
PerformanceMonitor(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> samplingInterval, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addDefaultCounters = true
)
```

**F#**<br />
``` F#
new : 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        samplingInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?addDefaultCounters : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _addDefaultCounters = defaultArg addDefaultCounters true
*)
-> PerformanceMonitor
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.PerformanceMonitor = function(processName, samplingInterval, addDefaultCounters);
```


#### Parameters
&nbsp;<dl><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> whose performance is to be monitored.</dd><dt>samplingInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Interval, in milliseconds, at which the <a href="P_GSF_Diagnostics_PerformanceMonitor_Counters">Counters</a> are to be sampled.</dd><dt>addDefaultCounters (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to add default counters; otherwise `false`.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor Class</a><br /><a href="Overload_GSF_Diagnostics_PerformanceMonitor__ctor">PerformanceMonitor Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />