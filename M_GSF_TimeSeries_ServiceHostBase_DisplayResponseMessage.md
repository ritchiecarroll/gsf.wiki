# ServiceHostBase.DisplayResponseMessage Method 
 

Displays a response message to client requester.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void DisplayResponseMessage(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Sub DisplayResponseMessage ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>,
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void DisplayResponseMessage(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
abstract DisplayResponseMessage : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
override DisplayResponseMessage : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function DisplayResponseMessage(requestInfo, status, ... args);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted status message to send to client.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments of the formatted status message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />