# ClientBase.Create Method 
 

Create a communications client

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Communication_IClient">IClient</a> Create(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Communication_IClient">IClient</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Communication_IClient">IClient</a>^ Create(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString
)
```

**F#**<br />
``` F#
static member Create : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Communication_IClient">IClient</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ClientBase.Create = function(connectionString);
```


#### Parameters
&nbsp;<dl><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Connection string for the client.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Communication_IClient">IClient</a><br />A communications client.

## Remarks
Note that typical connection string should be prefixed with a "protocol=tcp", "protocol=udp", "protocol=serial" or "protocol=file"

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />