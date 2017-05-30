# PerformanceMonitor.FindCounter Method (String)
 

Returns a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object matching the specified counter name.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> FindCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> counterName
)
```

**VB**<br />
``` VB
Public Function FindCounter ( 
	counterName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>^ FindCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ counterName
)
```

**F#**<br />
``` F#
member FindCounter : 
        counterName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> 

```

**JavaScript**<br />
``` JavaScript
function FindCounter(counterName);
```


#### Parameters
&nbsp;<dl><dt>counterName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a><br />A <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object if a match is found; otherwise null.

## Remarks
First <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> with matching name is returned. If same name exists within multiple monitored categories, use <a href="M_GSF_Diagnostics_PerformanceMonitor_FindCounter_1">FindCounter(String, String)</a> overload instead.

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor Class</a><br /><a href="Overload_GSF_Diagnostics_PerformanceMonitor_FindCounter">FindCounter Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />