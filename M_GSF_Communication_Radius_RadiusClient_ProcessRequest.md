# RadiusClient.ProcessRequest Method 
 

Send a request to the server and waits for a response back.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> ProcessRequest(
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> request
)
```

**VB**<br />
``` VB
Public Function ProcessRequest ( 
	request As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>
) As <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ ProcessRequest(
	<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>^ request
)
```

**F#**<br />
``` F#
member ProcessRequest : 
        request : <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> -> <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> 

```

**JavaScript**<br />
``` JavaScript
function ProcessRequest(request);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="T_GSF_Communication_Radius_RadiusPacket">GSF.Communication.Radius.RadiusPacket</a><br />Request to be sent to the server.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a><br />Response packet if a valid response is received from the server; otherwise Nothing.

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusClient">RadiusClient Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />