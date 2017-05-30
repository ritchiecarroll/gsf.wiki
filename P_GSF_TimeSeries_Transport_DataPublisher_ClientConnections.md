# DataPublisher.ClientConnections Property 
 

Gets dictionary of connected clients.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>> ClientConnections { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property ClientConnections As <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>)
	Get
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>^>^ ClientConnections {
	<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>^>^ get ();
}
```

**F#**<br />
``` F#
member ClientConnections : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_ClientConnections();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>)

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />