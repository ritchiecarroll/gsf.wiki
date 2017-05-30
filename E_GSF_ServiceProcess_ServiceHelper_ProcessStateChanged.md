# ServiceHelper.ProcessStateChanged Event
 

Occurs when the state of a defined <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> changes.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>> ProcessStateChanged
```

**VB**<br />
``` VB
Public Event ProcessStateChanged As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^ ProcessStateChanged {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>^>^ value);
}
```

**F#**<br />
``` F#
member ProcessStateChanged : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ProcessStateChanged(value);
function remove_ProcessStateChanged(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the <a href="P_GSF_ServiceProcess_ServiceProcess_Name">Name</a>.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the <a href="P_GSF_ServiceProcess_ServiceProcess_CurrentState">CurrentState</a>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />