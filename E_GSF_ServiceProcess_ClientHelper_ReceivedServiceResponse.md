# ClientHelper.ReceivedServiceResponse Event
 

Occurs when a custom <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> is received from the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>>> ReceivedServiceResponse
```

**VB**<br />
``` VB
Public Event ReceivedServiceResponse As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^>^>^ ReceivedServiceResponse {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedServiceResponse : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedServiceResponse(value);
function remove_ReceivedServiceResponse(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>))

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />