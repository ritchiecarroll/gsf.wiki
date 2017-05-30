# ServerBase.ReceiveClientDataComplete Event
 

Occurs when data received from a client has been processed and is ready for consumption.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceiveClientDataComplete
```

**VB**<br />
``` VB
Public Event ReceiveClientDataComplete As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_3">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(), <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceiveClientDataComplete {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceiveClientDataComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
override ReceiveClientDataComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_3">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceiveClientDataComplete(value);
function remove_ReceiveClientDataComplete(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_3">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

#### Implements
<a href="E_GSF_Communication_IServer_ReceiveClientDataComplete">IServer.ReceiveClientDataComplete</a><br />

## Remarks
<a href="F_GSF_EventArgs_3_Argument1">Argument1</a> is the ID of the client from which data is received.<br /><a href="F_GSF_EventArgs_3_Argument2">Argument2</a> is a new buffer containing post-processed data received from the client starting at index zero.<br /><a href="F_GSF_EventArgs_3_Argument3">Argument3</a> is the number of post-processed bytes received in the buffer from the client.

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />