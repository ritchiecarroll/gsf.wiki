# ServiceHelper.OnProcessStateChanged Method 
 

Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ProcessStateChanged">ProcessStateChanged</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnProcessStateChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName,
	<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a> processState
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnProcessStateChanged ( 
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	processState As <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnProcessStateChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName, 
	<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a> processState
)
```

**F#**<br />
``` F#
abstract OnProcessStateChanged : 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        processState : <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a> -> unit 
override OnProcessStateChanged : 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        processState : <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnProcessStateChanged(processName, processState);
```


#### Parameters
&nbsp;<dl><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> whose state changed.</dd><dt>processState</dt><dd>Type: <a href="T_GSF_ServiceProcess_ServiceProcessState">GSF.ServiceProcess.ServiceProcessState</a><br />New <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a> of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />