# IaonSession.OnProcessException Method 
 

Raises <a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessException">ProcessException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnProcessException(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnProcessException ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnProcessException(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
)
```

**F#**<br />
``` F#
abstract OnProcessException : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnProcessException : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnProcessException(sender, ex);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object source raising the event.</dd><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Processing <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />