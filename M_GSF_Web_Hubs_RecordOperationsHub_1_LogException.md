# RecordOperationsHub(*T*).LogException Method 
 

Logs an exception to hub client and any provided log exception delegate.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void LogException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> logToClient = true
)
```

**VB**<br />
``` VB
Protected Sub LogException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>,
	Optional logToClient As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
protected:
void LogException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> logToClient = true
)
```

**F#**<br />
``` F#
member LogException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> * 
        ?logToClient : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _logToClient = defaultArg logToClient true
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function LogException(ex, logToClient);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to log.</dd><dt>logToClient (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if message should be logged to hub client.</dd></dl>

## Remarks
When *logToClient* is `true`, function will call "sendErrorMessage" Javascript hub client function if defined.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T) Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />