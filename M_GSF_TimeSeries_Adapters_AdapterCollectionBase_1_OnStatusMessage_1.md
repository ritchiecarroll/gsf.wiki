# AdapterCollectionBase(*T*).OnStatusMessage Method (String)
 

**Note: This API is now obsolete.**

Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
protected void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>
Protected Sub OnStatusMessage ( 
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
void OnStatusMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>]
member OnStatusMessage : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnStatusMessage(status);
```


#### Parameters
&nbsp;<dl><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New status message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage">OnStatusMessage Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />