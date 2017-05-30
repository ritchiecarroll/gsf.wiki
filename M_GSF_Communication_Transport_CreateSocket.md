# Transport.CreateSocket Method 
 

Creates a <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> for the specified *port* and *protocol*.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> CreateSocket(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> address,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> port,
	<a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">ProtocolType</a> protocol,
	<a href="T_GSF_Communication_IPStack">IPStack</a> stack,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowDualStackSocket = true
)
```

**VB**<br />
``` VB
Public Shared Function CreateSocket ( 
	address As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	port As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	protocol As <a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">ProtocolType</a>,
	stack As <a href="T_GSF_Communication_IPStack">IPStack</a>,
	Optional allowDualStackSocket As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>^ CreateSocket(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ address, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> port, 
	<a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">ProtocolType</a> protocol, 
	<a href="T_GSF_Communication_IPStack">IPStack</a> stack, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowDualStackSocket = true
)
```

**F#**<br />
``` F#
static member CreateSocket : 
        address : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        port : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        protocol : <a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">ProtocolType</a> * 
        stack : <a href="T_GSF_Communication_IPStack">IPStack</a> * 
        ?allowDualStackSocket : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _allowDualStackSocket = defaultArg allowDualStackSocket true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.CreateSocket = function(address, port, protocol, stack, allowDualStackSocket);
```


#### Parameters
&nbsp;<dl><dt>address</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The local address where the <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> will be bound.</dd><dt>port</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The port number at which the <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> will be bound.</dd><dt>protocol</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">System.Net.Sockets.ProtocolType</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/4k4cbcbz" target="_blank">ProtocolType</a> values.</dd><dt>stack</dt><dd>Type: <a href="T_GSF_Communication_IPStack">GSF.Communication.IPStack</a><br />Desired IP stack to use.</dd><dt>allowDualStackSocket (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if dual-mode socket is allowed when endpoint address is IPv6.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> object.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />