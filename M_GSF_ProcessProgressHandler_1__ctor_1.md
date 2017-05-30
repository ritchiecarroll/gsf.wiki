# ProcessProgressHandler(*TUnit*) Constructor (Action(ProcessProgress(*TUnit*)), String, *TUnit*)
 

Constructs a new process progress handler for the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ProcessProgressHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>> progressHandler,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName,
	TUnit total
)
```

**VB**<br />
``` VB
Public Sub New ( 
	progressHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of TUnit)),
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	total As TUnit
)
```

**C++**<br />
``` C++
public:
ProcessProgressHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>^>^ progressHandler, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName, 
	TUnit total
)
```

**F#**<br />
``` F#
new : 
        progressHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><'TUnit>> * 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        total : 'TUnit -> ProcessProgressHandler
```

**JavaScript**<br />
``` JavaScript
GSF.ProcessProgressHandler = function(progressHandler, processName, total);
```


#### Parameters
&nbsp;<dl><dt>progressHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="T_GSF_ProcessProgressHandler_1">*TUnit*</a>))<br />Delegate callback to invoke as process progresses.</dd><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Descriptive name of process, if useful.</dd><dt>total</dt><dd>Type: <a href="T_GSF_ProcessProgressHandler_1">*TUnit*</a><br />Total number of units to be processed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit) Class</a><br /><a href="Overload_GSF_ProcessProgressHandler_1__ctor">ProcessProgressHandler(TUnit) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />