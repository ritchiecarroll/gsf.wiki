# RadiusClient.NewPinModeMessage3 Property 
 

Gets or sets the text for comparing with the text of ReplyMessage attribute in an AccessChallenge server response to determine whether or not Step 3 (new pin is accepted in attempts #2) of creating a new pin was successful.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> NewPinModeMessage3 { get; set; }
```

**VB**<br />
``` VB
Public Property NewPinModeMessage3 As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ NewPinModeMessage3 {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member NewPinModeMessage3 : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_NewPinModeMessage3();
function set_NewPinModeMessage3(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Text for "New Pin" mode's third message.

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusClient">RadiusClient Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />