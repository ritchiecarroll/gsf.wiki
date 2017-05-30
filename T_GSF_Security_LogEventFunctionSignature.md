# LogEventFunctionSignature Delegate
 

Defines the function signature delegate used for logging events from the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void LogEventFunctionSignature(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	<a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">EventLogEntryType</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> eventID
)
```

**VB**<br />
``` VB
Public Delegate Sub LogEventFunctionSignature ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">EventLogEntryType</a>,
	eventID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public delegate void LogEventFunctionSignature(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">EventLogEntryType</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> eventID
)
```

**F#**<br />
``` F#
type LogEventFunctionSignature = 
    delegate of 
        source : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">EventLogEntryType</a> * 
        eventID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit
```

**JavaScript**<br />
``` JavaScript
function(source, message, type, eventID);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The source by which the application is registered on the specified computer.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to write to the event log.</dd><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">System.Diagnostics.EventLogEntryType</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/chx09fy8" target="_blank">EventLogEntryType</a> values.</dd><dt>eventID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The application-specific identifier for the event.</dd></dl>

## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br />