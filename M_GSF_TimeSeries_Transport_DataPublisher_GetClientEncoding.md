# DataPublisher.GetClientEncoding Method 
 

Gets the text encoding associated with a particular client.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> GetClientEncoding(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**VB**<br />
``` VB
Protected Function GetClientEncoding ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>^ GetClientEncoding(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**F#**<br />
``` F#
member GetClientEncoding : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> 

```

**JavaScript**<br />
``` JavaScript
function GetClientEncoding(clientID);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a><br />Text encoding associated with a particular client.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />