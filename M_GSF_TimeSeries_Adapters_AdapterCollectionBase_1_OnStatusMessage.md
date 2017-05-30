# AdapterCollectionBase(*T*).OnStatusMessage Method (MessageLevel, String, String, MessageFlags)
 

Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnStatusMessage(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> eventName = null,
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnStatusMessage ( 
	level As <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>,
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional eventName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional flags As <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
)
```

**C++**<br />
``` C++
protected:
virtual void OnStatusMessage(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ eventName = nullptr, 
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>::None
)
```

**F#**<br />
``` F#
abstract OnStatusMessage : 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?eventName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?flags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> 
(* Defaults:
        let _eventName = defaultArg eventName null
        let _flags = defaultArg flags <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
*)
-> unit 
override OnStatusMessage : 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?eventName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?flags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> 
(* Defaults:
        let _eventName = defaultArg eventName null
        let _flags = defaultArg flags <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function OnStatusMessage(level, status, eventName, flags);
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageLevel">GSF.Diagnostics.MessageLevel</a><br />The <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> to assign to this message</dd><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New status message.</dd><dt>eventName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A fixed string to classify this event; defaults to `null`.</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageFlags">GSF.Diagnostics.MessageFlags</a><br /><a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> to use, if any; defaults to <a href="T_GSF_Diagnostics_MessageFlags">None</a>.</dd></dl>

## Remarks
 should be a constant string value associated with what type of message is being generated. In general, there should only be a few dozen distinct event names per class. Exceeding this threshold will cause the EventName to be replaced with a general warning that a usage issue has occurred.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage">OnStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />