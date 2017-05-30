# RadiusClient.Authenticate Method (String, String, Byte[])
 

Authenticates the username and password against the RADIUS server.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] state
)
```

**VB**<br />
``` VB
Public Function Authenticate ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	state As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
) As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ state
)
```

**F#**<br />
``` F#
member Authenticate : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        state : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> 

```

**JavaScript**<br />
``` JavaScript
function Authenticate(username, password, state);
```


#### Parameters
&nbsp;<dl><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username to be authenticated.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password to be authenticated.</dd><dt>state</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />State value from a previous challenge response.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a><br />Response packet received from the server for the authentication request.

## Remarks

The type of response packet (if any) will be one of the following: AccessAccept: If the authentication is successful.AccessReject: If the authentication is not successful.AccessChallenge: If the server need more information from the user.

When an AccessChallenge response packet is received from the server, it contains a State attribute that must be included in the AccessRequest packet that is being sent in response to the AccessChallenge response. So if this method returns an AccessChallenge packet, then this method is to be called again with the requested information (from ReplyMessage attribute) in the password field and the value State attribute.


## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusClient">RadiusClient Class</a><br /><a href="Overload_GSF_Communication_Radius_RadiusClient_Authenticate">Authenticate Overload</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />