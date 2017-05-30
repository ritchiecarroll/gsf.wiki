# IHubClient.LogStatusMessageFunction Property 
 

Gets or sets delegate to use to log status messages.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> LogStatusMessageFunction { get; set; }
```

**VB**<br />
``` VB
Property LogStatusMessageFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)
	Get
	Set
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ LogStatusMessageFunction {
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ value);
}
```

**F#**<br />
``` F#
abstract LogStatusMessageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LogStatusMessageFunction();
function set_LogStatusMessageFunction(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_IHubClient">IHubClient Interface</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />