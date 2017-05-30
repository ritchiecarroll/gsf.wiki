# ProcessProgress(*TUnit*) Constructor (String, String, *TUnit*, *TUnit*)
 

Constructs a new instance of the <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> class using specified parameters.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ProcessProgress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processMessage,
	TUnit total,
	TUnit complete
)
```

**VB**<br />
``` VB
Public Sub New ( 
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	processMessage As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	total As TUnit,
	complete As TUnit
)
```

**C++**<br />
``` C++
public:
ProcessProgress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processMessage, 
	TUnit total, 
	TUnit complete
)
```

**F#**<br />
``` F#
new : 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        processMessage : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        total : 'TUnit * 
        complete : 'TUnit -> ProcessProgress
```

**JavaScript**<br />
``` JavaScript
GSF.ProcessProgress = function(processName, processMessage, total, complete);
```


#### Parameters
&nbsp;<dl><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of process for which progress is being monitored.</dd><dt>processMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Current processing message, if any.</dd><dt>total</dt><dd>Type: <a href="T_GSF_ProcessProgress_1">*TUnit*</a><br />Total number of units to be processed.</dd><dt>complete</dt><dd>Type: <a href="T_GSF_ProcessProgress_1">*TUnit*</a><br />Number of units completed processing so far.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit) Class</a><br /><a href="Overload_GSF_ProcessProgress_1__ctor">ProcessProgress(TUnit) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />