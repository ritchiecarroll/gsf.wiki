# PerformanceMonitor.AddCounter Method (String, String, String, String, String)
 

Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> categoryName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> counterName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> instanceName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> aliasName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> valueUnit
)
```

**VB**<br />
``` VB
Public Sub AddCounter ( 
	categoryName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	counterName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	instanceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	aliasName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	valueUnit As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void AddCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ categoryName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ counterName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ instanceName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ aliasName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ valueUnit
)
```

**F#**<br />
``` F#
member AddCounter : 
        categoryName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        counterName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        instanceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        aliasName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        valueUnit : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddCounter(categoryName, counterName, instanceName, aliasName, valueUnit);
```


#### Parameters
&nbsp;<dl><dt>categoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter category (performance object) with which this performance counter is associated.</dd><dt>counterName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter.</dd><dt>instanceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter category instance, or an empty string (""), if the category contains a single instance.</dd><dt>aliasName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The alias name for the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object.</dd><dt>valueUnit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The measurement unit for the statistical values of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor Class</a><br /><a href="Overload_GSF_Diagnostics_PerformanceMonitor_AddCounter">AddCounter Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />