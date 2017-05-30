# IClientSubscription.OnProcessingCompleted Method 
 

Explicitly raises the <a href="E_GSF_TimeSeries_Adapters_IInputAdapter_ProcessingComplete">ProcessingComplete</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void OnProcessingCompleted(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> e
)
```

**VB**<br />
``` VB
Sub OnProcessingCompleted ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
)
```

**C++**<br />
``` C++
void OnProcessingCompleted(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^ e
)
```

**F#**<br />
``` F#
abstract OnProcessingCompleted : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnProcessingCompleted(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br /><a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a> raising the notification.</dd><dt>e</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />Event arguments for notification, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription Interface</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />