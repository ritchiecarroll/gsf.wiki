# ServerBase.Create Method 
 

Create a communications server

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Communication_IServer">IServer</a> Create(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationString
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	configurationString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Communication_IServer">IServer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Communication_IServer">IServer</a>^ Create(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationString
)
```

**F#**<br />
``` F#
static member Create : 
        configurationString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Communication_IServer">IServer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ServerBase.Create = function(configurationString);
```


#### Parameters
&nbsp;<dl><dt>configurationString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The configuration string for the server.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Communication_IServer">IServer</a><br />A communications server.

## Remarks
Note that typical configuration string should be prefixed with a "protocol=tcp" or a "protocol=udp"

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />