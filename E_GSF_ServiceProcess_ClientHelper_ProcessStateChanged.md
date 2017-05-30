# ClientHelper.ProcessStateChanged Event
 

Occurs when the state of a <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> is changed.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>>> ProcessStateChanged
```

**VB**<br />
``` VB
Public Event ProcessStateChanged As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_ObjectState_1">ObjectState</a>(Of <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>)))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^>^ ProcessStateChanged {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^>^ value);
}
```

**F#**<br />
``` F#
member ProcessStateChanged : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ObjectState_1">ObjectState</a><<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>>>

```

**JavaScript**<br />
``` JavaScript
function add_ProcessStateChanged(value);
function remove_ProcessStateChanged(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_ObjectState_1">ObjectState</a>(<a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>)))

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />