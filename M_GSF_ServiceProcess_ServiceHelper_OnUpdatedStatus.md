# ServiceHelper.OnUpdatedStatus Method 
 

Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_UpdatedStatus">UpdatedStatus</a> event with the updated status message.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUpdatedStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	<a href="T_GSF_UpdateType">UpdateType</a> type
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUpdatedStatus ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="T_GSF_UpdateType">UpdateType</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUpdatedStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	<a href="T_GSF_UpdateType">UpdateType</a> type
)
```

**F#**<br />
``` F#
abstract OnUpdatedStatus : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> -> unit 
override OnUpdatedStatus : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUpdatedStatus(clientID, status, type);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client receiving the message.</dd><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Updated status message.</dd><dt>type</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br /><a href="T_GSF_UpdateType">UpdateType</a> of status message.</dd></dl>

## Remarks
This overload combines string.Format and SendStatusMessage for convenience.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />