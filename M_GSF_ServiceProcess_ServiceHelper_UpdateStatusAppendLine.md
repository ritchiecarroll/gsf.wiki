# ServiceHelper.UpdateStatusAppendLine Method (UpdateType, String, Object[])
 

Provides a line terminated status update to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateStatusAppendLine(
	<a href="T_GSF_UpdateType">UpdateType</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Public Sub UpdateStatusAppendLine ( 
	type As <a href="T_GSF_UpdateType">UpdateType</a>,
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
public:
void UpdateStatusAppendLine(
	<a href="T_GSF_UpdateType">UpdateType</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
member UpdateStatusAppendLine : 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateStatusAppendLine(type, message, ... args);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br />One of the <a href="T_GSF_UpdateType">UpdateType</a> values.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text message to be transmitted to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments to be used for formatting the *message*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_UpdateStatusAppendLine">UpdateStatusAppendLine Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />