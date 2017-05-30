# AdapterCollectionBase(*T*).OnStatusMessage Method (String, Object[])
 

**Note: This API is now obsolete.**

Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event with a formatted status message.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
protected void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> formattedStatus,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>
Protected Sub OnStatusMessage ( 
	formattedStatus As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ formattedStatus, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>]
member OnStatusMessage : 
        formattedStatus : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnStatusMessage(formattedStatus, ... args);
```


#### Parameters
&nbsp;<dl><dt>formattedStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted status message.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments for *formattedStatus*.</dd></dl>

## Remarks
This overload combines string.Format and SendStatusMessage for convenience.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage">OnStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />