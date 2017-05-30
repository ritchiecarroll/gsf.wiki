# NewLogMessageEventHandler Delegate
 

A log message delegate

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void NewLogMessageEventHandler(
	<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> logMessage
)
```

**VB**<br />
``` VB
Public Delegate Sub NewLogMessageEventHandler ( 
	logMessage As <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>
)
```

**C++**<br />
``` C++
public delegate void NewLogMessageEventHandler(
	<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>^ logMessage
)
```

**F#**<br />
``` F#
type NewLogMessageEventHandler = 
    delegate of 
        logMessage : <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> -> unit
```

**JavaScript**<br />
``` JavaScript
function(logMessage);
```


#### Parameters
&nbsp;<dl><dt>logMessage</dt><dd>Type: <a href="T_GSF_Diagnostics_LogMessage">GSF.Diagnostics.LogMessage</a><br />the log message</dd></dl>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />