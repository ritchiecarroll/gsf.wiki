# ServerBase Constructor (TransportProtocol, String)
 

Initializes a new instance of the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ServerBase(
	<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> transportProtocol,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationString
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	transportProtocol As <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>,
	configurationString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
ServerBase(
	<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> transportProtocol, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationString
)
```

**F#**<br />
``` F#
new : 
        transportProtocol : <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> * 
        configurationString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> ServerBase
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ServerBase = function(transportProtocol, configurationString);
```


#### Parameters
&nbsp;<dl><dt>transportProtocol</dt><dd>Type: <a href="T_GSF_Communication_TransportProtocol">GSF.Communication.TransportProtocol</a><br />One of the <a href="P_GSF_Communication_ServerBase_TransportProtocol">TransportProtocol</a> values.</dd><dt>configurationString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The data used by the server for initialization.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="Overload_GSF_Communication_ServerBase__ctor">ServerBase Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />