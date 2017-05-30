# IaonSession.OnStatusMessage Method (Object, String, UpdateType, Object[])
 

Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_StatusMessage">StatusMessage</a> event with a formatted status message.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> formattedStatus,
	<a href="T_GSF_UpdateType">UpdateType</a> type,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnStatusMessage ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	formattedStatus As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="T_GSF_UpdateType">UpdateType</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ formattedStatus, 
	<a href="T_GSF_UpdateType">UpdateType</a> type, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
abstract OnStatusMessage : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        formattedStatus : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
override OnStatusMessage : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        formattedStatus : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnStatusMessage(sender, formattedStatus, type, ... args);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object source raising the event.</dd><dt>formattedStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted status message.</dd><dt>type</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br /><a href="T_GSF_UpdateType">UpdateType</a> of status message.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments for *formattedStatus*.</dd></dl>

## Remarks
This overload combines string.Format and SendStatusMessage for convenience.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_IaonSession_OnStatusMessage">OnStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />