# ServiceHostBase.DisplayStatusMessage Method (String, UpdateType, Boolean, Object[])
 

Displays a broadcast message to all subscribed clients.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void DisplayStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	<a href="T_GSF_UpdateType">UpdateType</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> publishToLog,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Sub DisplayStatusMessage ( 
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="T_GSF_UpdateType">UpdateType</a>,
	publishToLog As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void DisplayStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	<a href="T_GSF_UpdateType">UpdateType</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> publishToLog, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
abstract DisplayStatusMessage : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        publishToLog : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
override DisplayStatusMessage : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        publishToLog : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function DisplayStatusMessage(status, type, publishToLog, ... args);
```


#### Parameters
&nbsp;<dl><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted status message to send to all clients.</dd><dt>type</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br /><a href="T_GSF_UpdateType">UpdateType</a> of message to send.</dd><dt>publishToLog</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if messages should be sent logging engine.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments of the formatted status message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="Overload_GSF_TimeSeries_ServiceHostBase_DisplayStatusMessage">DisplayStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />