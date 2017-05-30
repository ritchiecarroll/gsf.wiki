# DataContextOperations Constructor 
 

Creates a new <a href="T_GSF_Web_Hubs_DataContextOperations">DataContextOperations</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataContextOperations(
	<a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a> hub,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> logStatusMessageFunction = null,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> logExceptionFunction = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hub As <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>,
	settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional logStatusMessageFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>) = Nothing,
	Optional logExceptionFunction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
)
```

**C++**<br />
``` C++
public:
DataContextOperations(
	<a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>^ hub, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ logStatusMessageFunction = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ logExceptionFunction = nullptr
)
```

**F#**<br />
``` F#
new : 
        hub : <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a> * 
        settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?logStatusMessageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> * 
        ?logExceptionFunction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _logStatusMessageFunction = defaultArg logStatusMessageFunction null
        let _logExceptionFunction = defaultArg logExceptionFunction null
*)
-> DataContextOperations
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.DataContextOperations = function(hub, settingsCategory, logStatusMessageFunction, logExceptionFunction);
```


#### Parameters
&nbsp;<dl><dt>hub</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a><br />Parent hub.</dd><dt>settingsCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Setting category that contains the connection settings.</dd><dt>logStatusMessageFunction (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)<br />Delegate to use to log status messages, if any.</dd><dt>logExceptionFunction (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to use to log exceptions, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_DataContextOperations">DataContextOperations Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />