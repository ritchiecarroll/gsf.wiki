# LogSubscriptionFileWriter Constructor 
 

Creates a LogFileWriter that initially queues message

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogSubscriptionFileWriter(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> messageLimit
)
```

**VB**<br />
``` VB
Public Sub New ( 
	messageLimit As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
LogSubscriptionFileWriter(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> messageLimit
)
```

**F#**<br />
``` F#
new : 
        messageLimit : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> LogSubscriptionFileWriter
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogSubscriptionFileWriter = function(messageLimit);
```


#### Parameters
&nbsp;<dl><dt>messageLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the number of messages to maintain</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogSubscriptionFileWriter">LogSubscriptionFileWriter Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />