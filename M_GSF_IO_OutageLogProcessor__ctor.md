# OutageLogProcessor Constructor 
 

Creates a <a href="T_GSF_IO_OutageLogProcessor">OutageLogProcessor</a> using a pre-initialized <a href="T_GSF_IO_OutageLog">OutageLog</a>.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public OutageLogProcessor(
	<a href="T_GSF_IO_OutageLog">OutageLog</a> outageLog,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_IO_Outage">Outage</a>> processOutageFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="T_GSF_IO_Outage">Outage</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> canProcessOutageFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> processExceptionHandler,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processingInterval
)
```

**VB**<br />
``` VB
Public Sub New ( 
	outageLog As <a href="T_GSF_IO_OutageLog">OutageLog</a>,
	processOutageFunction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_IO_Outage">Outage</a>),
	canProcessOutageFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="T_GSF_IO_Outage">Outage</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>),
	processExceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>),
	processingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
OutageLogProcessor(
	<a href="T_GSF_IO_OutageLog">OutageLog</a>^ outageLog, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_IO_Outage">Outage</a>^>^ processOutageFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="T_GSF_IO_Outage">Outage</a>^, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ canProcessOutageFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ processExceptionHandler, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processingInterval
)
```

**F#**<br />
``` F#
new : 
        outageLog : <a href="T_GSF_IO_OutageLog">OutageLog</a> * 
        processOutageFunction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_IO_Outage">Outage</a>> * 
        canProcessOutageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="T_GSF_IO_Outage">Outage</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> * 
        processExceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> * 
        processingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> OutageLogProcessor
```

**JavaScript**<br />
``` JavaScript
GSF.IO.OutageLogProcessor = function(outageLog, processOutageFunction, canProcessOutageFunction, processExceptionHandler, processingInterval);
```


#### Parameters
&nbsp;<dl><dt>outageLog</dt><dd>Type: <a href="T_GSF_IO_OutageLog">GSF.IO.OutageLog</a><br />Pre-initialized <a href="T_GSF_IO_OutageLog">OutageLog</a> to process.</dd><dt>processOutageFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_IO_Outage">Outage</a>)<br />A delegate that defines a processing function for an <a href="T_GSF_IO_Outage">Outage</a>.</dd><dt>canProcessOutageFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_IO_Outage">Outage</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A delegate that determines if an <a href="T_GSF_IO_Outage">Outage</a> can currently be processed.</dd><dt>processExceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle any exceptions encountered while processing as <a href="T_GSF_IO_Outage">Outage</a>.</dd><dt>processingInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Processing interval, in milliseconds.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_OutageLogProcessor">OutageLogProcessor Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />