# UdpClient.ReceiveDataFrom Event
 

Occurs when unprocessed data has been received from the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceiveDataFrom
```

**VB**<br />
``` VB
Public Event ReceiveDataFrom As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_3">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceiveDataFrom {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
member ReceiveDataFrom : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceiveDataFrom(value);
function remove_ReceiveDataFrom(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_3">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

## Remarks

This event can be used to receive a notification that server data has arrived. The <a href="M_GSF_Communication_UdpClient_Read">Read(Byte[], Int32, Int32)</a> method can then be used to copy data to an existing buffer. In many cases it will be optimal to use an existing buffer instead of subscribing to the <a href="E_GSF_Communication_UdpClient_ReceiveDataFromComplete">ReceiveDataFromComplete</a> event.

<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the end-point that data has been received from.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the number of bytes received in the buffer from the server.


## See Also


#### Reference
<a href="T_GSF_Communication_UdpClient">UdpClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />