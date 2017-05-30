# PerformanceCounter Constructor (String, String, String, String, String, Single, Boolean)
 

Initializes a new instance of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PerformanceCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> categoryName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> counterName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> instanceName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> aliasName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> valueUnit,
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> valueDivisor,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> readOnly = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	categoryName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	counterName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	instanceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	aliasName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	valueUnit As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	valueDivisor As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>,
	Optional readOnly As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
public:
PerformanceCounter(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ categoryName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ counterName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ instanceName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ aliasName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ valueUnit, 
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> valueDivisor, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> readOnly = true
)
```

**F#**<br />
``` F#
new : 
        categoryName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        counterName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        instanceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        aliasName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        valueUnit : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        valueDivisor : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> * 
        ?readOnly : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _readOnly = defaultArg readOnly true
*)
-> PerformanceCounter
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.PerformanceCounter = function(categoryName, counterName, instanceName, aliasName, valueUnit, valueDivisor, readOnly);
```


#### Parameters
&nbsp;<dl><dt>categoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter category (performance object) with which this performance counter is associated.</dd><dt>counterName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter.</dd><dt>instanceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the performance counter category instance, or an empty string (""), if the category contains a single instance.</dd><dt>aliasName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The alias name for the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object.</dd><dt>valueUnit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The measurement unit for the statistical values of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object.</dd><dt>valueDivisor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The divisor to be applied to the statistical values of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object.</dd><dt>readOnly (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if this counter is read-only.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter Class</a><br /><a href="Overload_GSF_Diagnostics_PerformanceCounter__ctor">PerformanceCounter Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />