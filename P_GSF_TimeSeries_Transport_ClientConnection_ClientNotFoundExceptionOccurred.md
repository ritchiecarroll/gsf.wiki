# ClientConnection.ClientNotFoundExceptionOccurred Property 
 

Gets or sets flag that indicates if the socket exception for "No client found for ID [Guid]" has been thrown.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ClientNotFoundExceptionOccurred { get; set; }
```

**VB**<br />
``` VB
Public Property ClientNotFoundExceptionOccurred As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ClientNotFoundExceptionOccurred {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member ClientNotFoundExceptionOccurred : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ClientNotFoundExceptionOccurred();
function set_ClientNotFoundExceptionOccurred(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Since this message might be thrown many times before the communications channel has had a chance to disconnect the socket, it is best to stop attempting to send data when this error has been encountered.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />