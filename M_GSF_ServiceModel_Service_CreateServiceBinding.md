# Service.CreateServiceBinding Method 
 

Creates a <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> based on the specified *address*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> CreateServiceBinding(
	ref <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> address,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> enableSecurity
)
```

**VB**<br />
``` VB
Public Shared Function CreateServiceBinding ( 
	ByRef address As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	enableSecurity As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a>^ CreateServiceBinding(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% address, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> enableSecurity
)
```

**F#**<br />
``` F#
static member CreateServiceBinding : 
        address : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref * 
        enableSecurity : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Service.CreateServiceBinding = function(address, enableSecurity);
```


#### Parameters
&nbsp;<dl><dt>address</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URI that is used to determine the type of <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> to be created.</dd><dt>enableSecurity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value that indicated whether security is to be enabled on the <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> object if a valid *address* is specified; otherwise null.

## Remarks
This list shows all valid address schemes that can be specified in the *address*:
&nbsp;<table><tr><th>Address Scheme</th><th>Usage</th></tr><tr><td><b>http://</b> or <b>http.soap11://</b></td><td>An *address* of <b>http.soap11://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms405774" target="_blank">BasicHttpBinding</a> and update the *address* to <b>http://localhost:2929</b>.</td></tr><tr><td><b>http.soap12://</b></td><td>An *address* of <b>http.soap12://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms586935" target="_blank">WSHttpBinding</a> and update the *address* to <b>http://localhost:2929</b>.</td></tr><tr><td><b>http.duplex://</b></td><td>An *address* of <b>http.duplex://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms586909" target="_blank">WSDualHttpBinding</a> and update the *address* to <b>http://localhost:2929</b>.</td></tr><tr><td><b>http.rest://</b></td><td>An *address* of <b>http.rest://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/bb343916" target="_blank">WebHttpBinding</a> and update the *address* to <b>http://localhost:2929</b>.</td></tr><tr><td><b>net.tcp://</b></td><td>An *address* of <b>net.tcp://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms576421" target="_blank">NetTcpBinding</a> and leave the *address* unchanged.</td></tr><tr><td><b>net.p2p://</b></td><td>An *address* of <b>net.p2p://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms576415" target="_blank">NetPeerTcpBinding</a> and leave the *address* unchanged.</td></tr><tr><td><b>net.pipe://</b></td><td>An *address* of <b>net.pipe://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms576406" target="_blank">NetNamedPipeBinding</a> and leave the *address* unchanged.</td></tr><tr><td><b>net.msmq://</b></td><td>An *address* of <b>net.msmq://localhost:2929</b> will create an <a href="http://msdn2.microsoft.com/en-us/library/ms576397" target="_blank">NetMsmqBinding</a> and leave the *address* unchanged.</td></tr></table>&nbsp;
The *enableSecurity* parameter value is ignored Mono deployments since security bindings are not implemented.


## See Also


#### Reference
<a href="T_GSF_ServiceModel_Service">Service Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />