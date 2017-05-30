# IaonSession.OnProcessingComplete Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessingComplete">ProcessingComplete</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnProcessingComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> e = null
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnProcessingComplete ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	Optional e As <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> = Nothing
)
```

**C++**<br />
``` C++
protected:
virtual void OnProcessingComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^ e = nullptr
)
```

**F#**<br />
``` F#
abstract OnProcessingComplete : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?e : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> 
(* Defaults:
        let _e = defaultArg e null
*)
-> unit 
override OnProcessingComplete : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?e : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> 
(* Defaults:
        let _e = defaultArg e null
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function OnProcessingComplete(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object source raising the event.</dd><dt>e (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br /><a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />