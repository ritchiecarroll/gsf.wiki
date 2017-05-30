# RadiusPacket.CreateRequestAuthenticator Method 
 

Generates an "Authenticator" value used in a RADIUS request packet sent by the client to server.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] CreateRequestAuthenticator(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sharedSecret
)
```

**VB**<br />
``` VB
Public Shared Function CreateRequestAuthenticator ( 
	sharedSecret As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ CreateRequestAuthenticator(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sharedSecret
)
```

**F#**<br />
``` F#
static member CreateRequestAuthenticator : 
        sharedSecret : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Radius.RadiusPacket.CreateRequestAuthenticator = function(sharedSecret);
```


#### Parameters
&nbsp;<dl><dt>sharedSecret</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The shared secret to be used in generating the output.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A byte array.

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />