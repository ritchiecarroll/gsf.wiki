# ClientHelper.AuthenticationFailure Event
 

Occurs when the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> fails to authenticate the <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>> AuthenticationFailure
```

**VB**<br />
``` VB
Public Event AuthenticationFailure As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ AuthenticationFailure {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member AuthenticationFailure : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_AuthenticationFailure(value);
function remove_AuthenticationFailure(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)

## Remarks
Set <a href="http://msdn2.microsoft.com/en-us/library/e1bcat2e" target="_blank">Cancel</a> to <b>true</b> to continue with connection attempts even after authentication fails. This can be useful for re-authenticating the <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a> using different <a href="P_GSF_ServiceProcess_ClientHelper_Username">Username</a> and <a href="P_GSF_ServiceProcess_ClientHelper_Password">Password</a>.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />