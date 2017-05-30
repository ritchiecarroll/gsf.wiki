# ServerBase.ReceiveClientData Event
 

Occurs when unprocessed data has been received from a client.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceiveClientData
```

**VB**<br />
``` VB
Public Event ReceiveClientData As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceiveClientData {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceiveClientData : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
override ReceiveClientData : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceiveClientData(value);
function remove_ReceiveClientData(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

#### Implements
<a href="E_GSF_Communication_IServer_ReceiveClientData">IServer.ReceiveClientData</a><br />

## Remarks

This event can be used to receive a notification that client data has arrived. The <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> method can then be used to copy data to an existing buffer. In many cases it will be optimal to use an existing buffer instead of subscribing to the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataComplete">ReceiveClientDataComplete</a> event, however, the data that is available after calling the <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> method will be the original unprocessed data received by the client, i.e., not optionally decrypted or decompressed data.

<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the ID of the client from which data is received.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the number of bytes received in the buffer from the client.


## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />