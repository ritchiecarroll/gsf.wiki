# PerformanceMonitor.FindCounters Method (String, String)
 

Returns <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> array matching the specified counter name.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>[] FindCounters(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> categoryName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> counterName
)
```

**VB**<br />
``` VB
Public Function FindCounters ( 
	categoryName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	counterName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>()
```

**C++**<br />
``` C++
public:
array<<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>^>^ FindCounters(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ categoryName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ counterName
)
```

**F#**<br />
``` F#
member FindCounters : 
        categoryName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        counterName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>[] 

```

**JavaScript**<br />
``` JavaScript
function FindCounters(categoryName, counterName);
```


#### Parameters
&nbsp;<dl><dt>categoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Category of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be retrieved.</dd><dt>counterName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a>[]<br />A <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> array of found matches, if any.

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor Class</a><br /><a href="Overload_GSF_Diagnostics_PerformanceMonitor_FindCounters">FindCounters Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />