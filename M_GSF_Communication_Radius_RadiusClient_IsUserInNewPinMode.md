# RadiusClient.IsUserInNewPinMode Method 
 

Determines whether or not the response indicates that the user account is in "New Pin" mode.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUserInNewPinMode(
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> response
)
```

**VB**<br />
``` VB
Public Function IsUserInNewPinMode ( 
	response As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUserInNewPinMode(
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ response
)
```

**F#**<br />
``` F#
member IsUserInNewPinMode : 
        response : <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function IsUserInNewPinMode(response);
```


#### Parameters
&nbsp;<dl><dt>response</dt><dd>Type: <a href="T_GSF_Communication_Radius_RadiusPacket">GSF.Communication.Radius.RadiusPacket</a><br />Response packet sent by the server.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the user account is in "New Pin" mode; otherwise False.

## Remarks

A user's account can be in the "New Pin" mode when set on the server.

NOTE: This method is specific to RSA RADIUS implementation.


## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusClient">RadiusClient Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />