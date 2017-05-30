# RecordOperationsHub(*T*).LogStatusMessage Method 
 

Logs a status message to hub client and any provided log status message delegate.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void LogStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	<a href="T_GSF_UpdateType">UpdateType</a> type = <a href="T_GSF_UpdateType">UpdateType</a>.Information,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> logToClient = true
)
```

**VB**<br />
``` VB
Protected Sub LogStatusMessage ( 
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional type As <a href="T_GSF_UpdateType">UpdateType</a> = <a href="T_GSF_UpdateType">UpdateType</a>.Information,
	Optional logToClient As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
protected:
void LogStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="T_GSF_UpdateType">UpdateType</a> type = <a href="T_GSF_UpdateType">UpdateType</a>::Information, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> logToClient = true
)
```

**F#**<br />
``` F#
member LogStatusMessage : 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        ?logToClient : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _type = defaultArg type <a href="T_GSF_UpdateType">UpdateType</a>.Information
        let _logToClient = defaultArg logToClient true
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function LogStatusMessage(message, type, logToClient);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message content to log.</dd><dt>type (Optional)</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br />Type of message to log.</dd><dt>logToClient (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if message should be logged to hub client.</dd></dl>

## Remarks
When *logToClient* is `true`, function will call "sendInfoMessage" Javascript hub client function if defined.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T) Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />