# ServiceClientBase.ClientHelper_ReceivedServiceResponse Method 
 

Client helper service response reception handler.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ClientHelper_ReceivedServiceResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>> e
)
```

**VB**<br />
``` VB
Protected Overridable Sub ClientHelper_ReceivedServiceResponse ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void ClientHelper_ReceivedServiceResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^>^ e
)
```

**F#**<br />
``` F#
abstract ClientHelper_ReceivedServiceResponse : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>> -> unit 
override ClientHelper_ReceivedServiceResponse : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ClientHelper_ReceivedServiceResponse(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Sending object.</dd><dt>e</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>)<br />Event argument containing the service response.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceClientBase">ServiceClientBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />