# IaonSession.OnStatusMessage Method (Object, String, UpdateType)
 

Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_StatusMessage">StatusMessage</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	<a href="T_GSF_UpdateType">UpdateType</a> type = <a href="T_GSF_UpdateType">UpdateType</a>.Information
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnStatusMessage ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional type As <a href="T_GSF_UpdateType">UpdateType</a> = <a href="T_GSF_UpdateType">UpdateType</a>.Information
)
```

**C++**<br />
``` C++
protected:
virtual void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	<a href="T_GSF_UpdateType">UpdateType</a> type = <a href="T_GSF_UpdateType">UpdateType</a>::Information
)
```

**F#**<br />
``` F#
abstract OnStatusMessage : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?type : <a href="T_GSF_UpdateType">UpdateType</a> 
(* Defaults:
        let _type = defaultArg type <a href="T_GSF_UpdateType">UpdateType</a>.Information
*)
-> unit 
override OnStatusMessage : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?type : <a href="T_GSF_UpdateType">UpdateType</a> 
(* Defaults:
        let _type = defaultArg type <a href="T_GSF_UpdateType">UpdateType</a>.Information
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function OnStatusMessage(sender, status, type);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object source raising the event.</dd><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New status message.</dd><dt>type (Optional)</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br /><a href="T_GSF_UpdateType">UpdateType</a> of status message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_IaonSession_OnStatusMessage">OnStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />