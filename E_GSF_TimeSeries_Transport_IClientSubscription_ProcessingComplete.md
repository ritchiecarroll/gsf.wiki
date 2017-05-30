# IClientSubscription.ProcessingComplete Event
 

Indicates to the host that processing for an input adapter (via temporal session) has completed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>> ProcessingComplete
```

**VB**<br />
``` VB
Event ProcessingComplete As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>))
```

**C++**<br />
``` C++
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>^, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^>^>^ ProcessingComplete {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>^, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>^, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ProcessingComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ProcessingComplete(value);
function remove_ProcessingComplete(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>, <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>))

## Remarks
This event is expected to only be raised when an input adapter has been designed to process a finite amount of data, e.g., reading a historical range of data during temporal processing.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription Interface</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />