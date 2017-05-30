# HubClientBase.LogStatusMessageFunction Property 
 

Gets or sets delegate to use to log status messages.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> LogStatusMessageFunction { get; set; }
```

**VB**<br />
``` VB
Public Property LogStatusMessageFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ LogStatusMessageFunction {
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract LogStatusMessageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> with get, set
override LogStatusMessageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_LogStatusMessageFunction();
function set_LogStatusMessageFunction(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)

#### Implements
<a href="P_GSF_Web_Hubs_IHubClient_LogStatusMessageFunction">IHubClient.LogStatusMessageFunction</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />