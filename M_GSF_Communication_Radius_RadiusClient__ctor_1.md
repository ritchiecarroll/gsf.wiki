# RadiusClient Constructor (String, String)
 

Creates an instance of RADIUS client for sending request to a RADIUS server.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RadiusClient(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> serverName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sharedSecret
)
```

**VB**<br />
``` VB
Public Sub New ( 
	serverName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	sharedSecret As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
RadiusClient(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ serverName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sharedSecret
)
```

**F#**<br />
``` F#
new : 
        serverName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        sharedSecret : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> RadiusClient
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Radius.RadiusClient = function(serverName, sharedSecret);
```


#### Parameters
&nbsp;<dl><dt>serverName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name or address of the RADIUS server.</dd><dt>sharedSecret</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Shared secret used for encryption and authentication.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusClient">RadiusClient Class</a><br /><a href="Overload_GSF_Communication_Radius_RadiusClient__ctor">RadiusClient Overload</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />