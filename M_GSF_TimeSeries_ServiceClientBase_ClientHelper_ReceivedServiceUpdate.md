# ServiceClientBase.ClientHelper_ReceivedServiceUpdate Method 
 

Client helper service update reception handler.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ClientHelper_ReceivedServiceUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> e
)
```

**VB**<br />
``` VB
Protected Overridable Sub ClientHelper_ReceivedServiceUpdate ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void ClientHelper_ReceivedServiceUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ e
)
```

**F#**<br />
``` F#
abstract ClientHelper_ReceivedServiceUpdate : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> unit 
override ClientHelper_ReceivedServiceUpdate : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ClientHelper_ReceivedServiceUpdate(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Sending object.</dd><dt>e</dt><dd>Type: <a href="T_GSF_EventArgs_2">GSF.EventArgs</a>(<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Event argument containing update type and associated message data.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceClientBase">ServiceClientBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />