# ClientHelper.OnProcessStateChanged Method 
 

Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ProcessStateChanged">ProcessStateChanged</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnProcessStateChanged(
	<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>> state
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnProcessStateChanged ( 
	state As <a href="T_GSF_ObjectState_1">ObjectState</a>(Of <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnProcessStateChanged(
	<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^ state
)
```

**F#**<br />
``` F#
abstract OnProcessStateChanged : 
        state : <a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>> -> unit 
override OnProcessStateChanged : 
        state : <a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnProcessStateChanged(state);
```


#### Parameters
&nbsp;<dl><dt>state</dt><dd>Type: <a href="T_GSF_ObjectState_1">GSF.ObjectState</a>(<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>)<br />New <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />