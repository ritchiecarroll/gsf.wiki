# Logger.AppendStackMessages Method (LogStackMessages)
 

Temporarily appends data to the thread's stack so the data can be propagated to any messages generated on this thread. Be sure to call Dispose on the returned object to remove this from the stack.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> AppendStackMessages(
	<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> messages
)
```

**VB**<br />
``` VB
Public Shared Function AppendStackMessages ( 
	messages As <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>^ AppendStackMessages(
	<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>^ messages
)
```

**F#**<br />
``` F#
static member AppendStackMessages : 
        messages : <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> -> <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger.AppendStackMessages = function(messages);
```


#### Parameters
&nbsp;<dl><dt>messages</dt><dd>Type: <a href="T_GSF_Diagnostics_LogStackMessages">GSF.Diagnostics.LogStackMessages</a><br />\[Missing <param name="messages"/> documentation for "M:GSF.Diagnostics.Logger.AppendStackMessages(GSF.Diagnostics.LogStackMessages)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.Logger.AppendStackMessages(GSF.Diagnostics.LogStackMessages)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_Logger">Logger Class</a><br /><a href="Overload_GSF_Diagnostics_Logger_AppendStackMessages">AppendStackMessages Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />