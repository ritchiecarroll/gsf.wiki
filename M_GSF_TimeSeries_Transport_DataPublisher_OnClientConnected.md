# DataPublisher.OnClientConnected Method 
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataPublisher_ClientConnected">ClientConnected</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnClientConnected(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> subscriberInfo
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnClientConnected ( 
	subscriberID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	connectionID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	subscriberInfo As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnClientConnected(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ subscriberInfo
)
```

**F#**<br />
``` F#
abstract OnClientConnected : 
        subscriberID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        connectionID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        subscriberInfo : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override OnClientConnected : 
        subscriberID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        connectionID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        subscriberInfo : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnClientConnected(subscriberID, connectionID, subscriberInfo);
```


#### Parameters
&nbsp;<dl><dt>subscriberID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Subscriber <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> (normally <a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberID">SubscriberID</a>).</dd><dt>connectionID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Connection identification (normally <a href="P_GSF_TimeSeries_Transport_ClientConnection_ConnectionID">ConnectionID</a>).</dd><dt>subscriberInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Subscriber information (normally <a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberInfo">SubscriberInfo</a>).</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />