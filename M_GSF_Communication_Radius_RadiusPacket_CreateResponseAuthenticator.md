# RadiusPacket.CreateResponseAuthenticator Method 
 

Generates an "Authenticator" value used in a RADIUS response packet sent by the server to client.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] CreateResponseAuthenticator(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sharedSecret,
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> requestPacket,
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> responsePacket
)
```

**VB**<br />
``` VB
Public Shared Function CreateResponseAuthenticator ( 
	sharedSecret As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	requestPacket As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>,
	responsePacket As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ CreateResponseAuthenticator(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sharedSecret, 
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ requestPacket, 
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ responsePacket
)
```

**F#**<br />
``` F#
static member CreateResponseAuthenticator : 
        sharedSecret : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        requestPacket : <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> * 
        responsePacket : <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Radius.RadiusPacket.CreateResponseAuthenticator = function(sharedSecret, requestPacket, responsePacket);
```


#### Parameters
&nbsp;<dl><dt>sharedSecret</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The shared secret key.</dd><dt>requestPacket</dt><dd>Type: <a href="T_GSF_Communication_Radius_RadiusPacket">GSF.Communication.Radius.RadiusPacket</a><br />RADIUS packet sent from client to server.</dd><dt>responsePacket</dt><dd>Type: <a href="T_GSF_Communication_Radius_RadiusPacket">GSF.Communication.Radius.RadiusPacket</a><br />RADIUS packet sent from server to client.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A byte array.

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />