# Adapter.OnStatusUpdate Method 
 

Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnStatusUpdate(
	<a href="T_GSF_UpdateType">UpdateType</a> updateType,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> updateMessage,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnStatusUpdate ( 
	updateType As <a href="T_GSF_UpdateType">UpdateType</a>,
	updateMessage As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void OnStatusUpdate(
	<a href="T_GSF_UpdateType">UpdateType</a> updateType, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ updateMessage, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
abstract OnStatusUpdate : 
        updateType : <a href="T_GSF_UpdateType">UpdateType</a> * 
        updateMessage : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
override OnStatusUpdate : 
        updateType : <a href="T_GSF_UpdateType">UpdateType</a> * 
        updateMessage : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnStatusUpdate(updateType, updateMessage, ... args);
```


#### Parameters
&nbsp;<dl><dt>updateType</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br /><a href="T_GSF_UpdateType">UpdateType</a> to send to <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.</dd><dt>updateMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Update message to send to <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments to be used when formatting the *updateMessage*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />