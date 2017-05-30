# ServiceHelper.UpdatedStatus Event
 

Provides notification of when status messages were sent to consumer(s).

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>>> UpdatedStatus
```

**VB**<br />
``` VB
Public Event UpdatedStatus As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_3">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^>^ UpdatedStatus {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^>^ value);
}
```

**F#**<br />
``` F#
member UpdatedStatus : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>>>,
    <a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_UpdatedStatus(value);
function remove_UpdatedStatus(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_3">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>))

## Remarks
<a href="F_GSF_EventArgs_3_Argument1">Argument1</a> is the ID of the consumer(s).<br /><a href="F_GSF_EventArgs_3_Argument2">Argument2</a> is the status message sent to consumer(s).<br /><a href="F_GSF_EventArgs_3_Argument3">Argument3</a> is the message <a href="T_GSF_UpdateType">UpdateType</a>.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />