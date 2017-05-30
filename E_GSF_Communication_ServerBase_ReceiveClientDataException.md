# ServerBase.ReceiveClientDataException Event
 

Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from a client.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>> ReceiveClientDataException
```

**VB**<br />
``` VB
Public Event ReceiveClientDataException As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ ReceiveClientDataException {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceiveClientDataException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>
override ReceiveClientDataException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceiveClientDataException(value);
function remove_ReceiveClientDataException(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>))

#### Implements
<a href="E_GSF_Communication_IServer_ReceiveClientDataException">IServer.ReceiveClientDataException</a><br />

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the ID of the client from which the data was being received.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> encountered when receiving data from a client.

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />