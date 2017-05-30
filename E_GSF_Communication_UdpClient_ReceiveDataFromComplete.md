# UdpClient.ReceiveDataFromComplete Event
 

Occurs when data received from the server has been processed and is ready for consumption.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceiveDataFromComplete
```

**VB**<br />
``` VB
Public Event ReceiveDataFromComplete As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_4">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(), <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceiveDataFromComplete {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>^, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
member ReceiveDataFromComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_4">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceiveDataFromComplete(value);
function remove_ReceiveDataFromComplete(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_4">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/t727k1bw" target="_blank">EndPoint</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms145083" target="_blank">IPPacketInformation</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

## Remarks
<a href="F_GSF_EventArgs_3_Argument1">Argument1</a> is the end-point that data has been received from.<br /><a href="F_GSF_EventArgs_3_Argument2">Argument2</a> is a new buffer containing post-processed data received from the server starting at index zero.<br /><a href="F_GSF_EventArgs_3_Argument3">Argument3</a> is the number of post-processed bytes received in the buffer from the server.

## See Also


#### Reference
<a href="T_GSF_Communication_UdpClient">UdpClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />