# UdpClient.ReceiveBufferSize Property 
 

Gets or sets the size of the buffer used by the client for receiving data from the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReceiveBufferSize { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property ReceiveBufferSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReceiveBufferSize {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) override;
}
```

**F#**<br />
``` F#
abstract ReceiveBufferSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override ReceiveBufferSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ReceiveBufferSize();
function set_ReceiveBufferSize(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Communication_IClient_ReceiveBufferSize">IClient.ReceiveBufferSize</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is either zero or negative.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_UdpClient">UdpClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />