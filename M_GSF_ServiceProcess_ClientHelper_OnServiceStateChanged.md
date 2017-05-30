# ClientHelper.OnServiceStateChanged Method 
 

Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ServiceStateChanged">ServiceStateChanged</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnServiceStateChanged(
	<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>> state
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnServiceStateChanged ( 
	state As <a href="T_GSF_ObjectState_1">ObjectState</a>(Of <a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnServiceStateChanged(
	<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>>^ state
)
```

**F#**<br />
``` F#
abstract OnServiceStateChanged : 
        state : <a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>> -> unit 
override OnServiceStateChanged : 
        state : <a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnServiceStateChanged(state);
```


#### Parameters
&nbsp;<dl><dt>state</dt><dd>Type: <a href="T_GSF_ObjectState_1">GSF.ObjectState</a>(<a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>)<br />New <a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />