# ClientBase Constructor (TransportProtocol, String)
 

Initializes a new instance of the client.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ClientBase(
	<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> transportProtocol,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	transportProtocol As <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>,
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
ClientBase(
	<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> transportProtocol, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString
)
```

**F#**<br />
``` F#
new : 
        transportProtocol : <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> * 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> ClientBase
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ClientBase = function(transportProtocol, connectionString);
```


#### Parameters
&nbsp;<dl><dt>transportProtocol</dt><dd>Type: <a href="T_GSF_Communication_TransportProtocol">GSF.Communication.TransportProtocol</a><br />One of the <a href="P_GSF_Communication_ClientBase_TransportProtocol">TransportProtocol</a> values.</dd><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The data used by the client for connection to a server.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="Overload_GSF_Communication_ClientBase__ctor">ClientBase Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />