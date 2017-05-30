# ClientHelper.OnReceivedServiceResponse Method 
 

Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceResponse">ReceivedServiceResponse</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedServiceResponse(
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> response
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedServiceResponse ( 
	response As <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedServiceResponse(
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^ response
)
```

**F#**<br />
``` F#
abstract OnReceivedServiceResponse : 
        response : <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> -> unit 
override OnReceivedServiceResponse : 
        response : <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedServiceResponse(response);
```


#### Parameters
&nbsp;<dl><dt>response</dt><dd>Type: <a href="T_GSF_ServiceProcess_ServiceResponse">GSF.ServiceProcess.ServiceResponse</a><br /><a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> received.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />